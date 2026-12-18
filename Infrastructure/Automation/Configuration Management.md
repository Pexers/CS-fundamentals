<h1 align='center'>Configuration Management</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

Configuration Management (CM) is the process of keeping systems, such as servers and the software running on them, in a desired state, and making sure they keep behaving as expected over time.

## Desired State & Idempotency

Most CM tools are declarative (see [Declarative Vs Imperative](./Infrastructure%20as%20Code.md#declarative-vs-imperative)): each task describes the desired state of a resource (e.g., _"the nginx package is installed"_) instead of the command to run. The tool checks the current state first and only changes what differs.

This makes tasks **idempotent**: running them once or many times gives the same result. They're safe to rerun, and rerunning them fixes [configuration drift](./Infrastructure%20as%20Code.md#mutable-vs-immutable-infrastructure). In Ansible, most modules are idempotent, but `command` and `shell` run every time unless guarded (e.g., with the `creates` argument).

## Push Vs Pull

- **Push**: a central node connects to the managed nodes and sends them the changes when someone runs it. Changes apply immediately, but drift is only fixed on the next run.
- **Pull**: an agent on each managed node periodically fetches its configuration from a central server and applies it. Drift is fixed automatically, and new nodes configure themselves when they start.

## Ansible

Ansible is a configuration management tool that can also be used for [Infrastructure as Code](./Infrastructure%20as%20Code.md). It applies the same changes to many machines at once from a single **control node**, instead of connecting to each machine over SSH and repeating the same tasks by hand.

- Maintained by Red Hat, which acquired it in 2015.
- Agentless: it connects to the managed nodes over SSH (Windows hosts can also use WinRM) and runs its tasks there. No agent has to be installed on them.
- Playbooks are YAML files. A Playbook contains Plays, and each Play contains Tasks.

The playbook and inventory files are stored on the control node (also called the **management node**).

<p align="center">
  <img alt="Ansible architecture" src="https://user-images.githubusercontent.com/47757441/223193218-00638914-67e7-4e62-85f9-41f3e96ca484.png" width="350">
</p>

### Ansible Automation Platform

Red Hat's enterprise product for running Ansible at scale across teams. Its central component, **automation controller** (formerly **Ansible Tower**), adds a web UI, a REST API, role-based access control, job scheduling, credential management and centralized logging. **AWX** is the open-source upstream project of automation controller.

### Ansible Vs Puppet Vs Chef Vs Salt

- **Agents**: Ansible is agentless and only needs SSH and Python on the managed nodes. Puppet and Chef require an agent on each node, and Salt usually runs an agent (_minion_), although it also has an agentless SSH mode.
- **Model** (see [Push Vs Pull](#push-vs-pull)): Ansible pushes changes from the control node, and Salt's master usually pushes commands to its minions. Puppet and Chef agents usually pull their configuration from a central server.
- **Language**: Ansible and Salt use YAML, which is easier to read than Chef's Ruby DSL or Puppet's own Ruby-like language.

### Components

- **Modules**: small programs that perform actions on the managed nodes, such as installing a package or copying a file. Each task calls a module. Ansible runs modules as standalone scripts on the target and exchanges data with them in JSON. Modules can be written in any language, but the ones shipped with Ansible use Python or PowerShell.
- **Plugins**: extend Ansible's core features and run on the control node, such as transforming data (filters), logging output (callbacks), connecting to hosts (connections) or reading inventory. They must be written in Python.
- **Roles**: reusable, self-contained units that group tasks, handlers, variables, files and templates to achieve a goal (e.g., install and configure a web server).
- **Collections**: a distribution format that bundles playbooks, roles, modules and plugins, usually shared through Ansible Galaxy.

To add functionality to Ansible, write a **module** if it should run on the managed nodes, or a **plugin** if it should change how Ansible itself works on the control node.

### Inventory

Inventory files list the managed nodes, organized in groups, so that tasks can run on many hosts at once. Patterns then select which hosts or groups to target.

The default inventory file is `/etc/ansible/hosts`. To use a different file, pass `-i <path>` on the command line or set `inventory` in the configuration file (`ansible.cfg`).

Hosts can be defined by **IP address** or **DNS name**. If the name isn't resolvable by DNS, set its address with the `ansible_host` variable.

The SSH user and private key are set with the `ansible_user` and `ansible_ssh_private_key_file` variables.

#### _Inventory file using INI format_

```ini
# Ungrouped hosts with and without DNS resolution respectively
example.com
web_server ansible_host=192.168.20.170

# Grouped hosts
[routers]
router_1 ansible_host=192.168.1.210
router_2 ansible_host=192.168.1.211

# Variables used by Ansible to connect via SSH
[routers:vars]
ansible_user=USERNAME
ansible_ssh_private_key_file=~/.ssh/id_ed25519
```

#### _Inventory file using YAML format_

```yaml
all:
  hosts:
    example.com:
    web_server:
      ansible_host: 192.168.20.170
  children:  # Groups
    routers:
      hosts:
        router_1:
          ansible_host: 192.168.1.210
        router_2:
          ansible_host: 192.168.1.211
      vars:
        ansible_user: USERNAME
        ansible_ssh_private_key_file: ~/.ssh/id_ed25519
```

Groups can also contain other groups, known as parent/child or nested groups. For example, if the production hosts are already in the `atlanta_prod` and `denver_prod` groups, a `production` group can include both. Adding or removing a host in a child group then updates the parent group too.

To create parent/child relationships between groups:
- in INI format, use the `:children` suffix (e.g., `[production:children]`).
- in YAML format, use the `children:` entry.

### Playbooks

A Playbook can contain multiple Plays. Each Play defines, among other things:
- `hosts`: the hosts or groups that run the Play's tasks.
- `remote_user`: the user to connect as, for instance `root`.

Modules are referenced by their fully qualified collection name (FQCN), such as `ansible.builtin.copy`. Short names like `copy` still work, but are discouraged.

#### _Playbook file with a single Play, three tasks and one handler_

```yaml
---
- name: install and start nginx server  # The play name
  hosts: web_server  # Host name or group
  remote_user: USERNAME
  become: true  # Run tasks with sudo

  tasks:
  - name: install nginx
    ansible.builtin.apt:  # or 'ansible.builtin.dnf' on Red Hat-based systems
      name: nginx
      state: present
      update_cache: true
  - name: copy nginx configuration
    ansible.builtin.copy:
      src: files/nginx.conf
      dest: /etc/nginx/nginx.conf
    notify: restart nginx  # Triggers the handler only if the file changed
  - name: start nginx
    ansible.builtin.service:
      name: nginx
      state: started

  handlers:
  - name: restart nginx
    ansible.builtin.service:
      name: nginx
      state: restarted
```

Handlers are tasks that only run when another task notifies them **and** that task made a change. They run once at the end of the Play, even if notified several times. They're mostly used to restart or reload services after a configuration change.

### Configuring SSH communication between Ansible hosts

1. Install the SSH server on the managed nodes using `apt install openssh-server`, and the client on the control node using `apt install openssh-client`.
2. Generate an SSH key pair on the control node using `ssh-keygen -t ed25519`.
3. Copy the public key to each managed node's `authorized_keys` file using `ssh-copy-id -i ~/.ssh/id_ed25519.pub USERNAME@IP_ADDRESS`.
4. Check the SSH connection with the private key using `ssh -i ~/.ssh/id_ed25519 USERNAME@IP_ADDRESS`.

### Ansible CLI cheatsheet

```sh
# Check that Ansible can log in to all hosts in the inventory and run Python on them
$ ansible all -i INVENTORY_FILE -m ping

# Run a playbook
$ ansible-playbook -i INVENTORY_FILE PLAYBOOK_FILE

# Dry run: show what would change without changing anything
$ ansible-playbook -i INVENTORY_FILE PLAYBOOK_FILE --check --diff
```
