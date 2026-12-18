<h1 align='center'>Operating Systems</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

> [!NOTE]
> Work in progress.

An operating system (OS) is the software that manages a computer's [hardware](./Hardware%20Components.md) and provides common services to the programs running on it. It decides which program gets to use the CPU, how memory is shared, and how programs access files and devices.

## Core Concepts

- **Kernel**: the core of the OS, which has full control over the hardware. It manages processes, memory, devices and file systems.
- **Kernel space Vs User space**: the kernel runs in a privileged mode with unrestricted access to the hardware, while applications run in an unprivileged _user space_. This isolation prevents a faulty or malicious program from crashing the entire system.
- **System calls**: the interface applications use to request services from the kernel, such as reading a file (`read`), creating a process (`fork`) or opening a network connection (`socket`).
- **Shell**: a program that interprets user commands and turns them into system calls, such as Bash or Zsh.
- **File system**: organizes how data is stored and retrieved on storage devices, such as ext4 on Linux, NTFS on Windows and APFS on macOS.
- **Device drivers**: kernel modules that allow the OS to communicate with specific hardware, such as GPUs or network cards.

### Processes Vs Threads

- **Process**: an instance of a running program, with its own isolated memory space, file descriptors and resources. A crash in one process doesn't affect the others.
- **Thread**: the smallest unit of execution within a process. Threads of the same process share its memory, which makes communication between them fast but requires synchronization (e.g., locks) to avoid _race conditions_.

The **scheduler** decides which process or thread runs on each CPU core and for how long. Switching between them is called a _context switch_, which is cheaper between threads than between processes since they share the same memory. See [Memory Management](./Memory%20Management.md) for how the OS manages memory.

## Linux

### Linux Vs Unix

Linux is not Unix, but a Unix-like operating system. Linus Torvalds wrote the Linux kernel from scratch in 1991, so it shares no Unix source code. However, it follows the Unix design and is largely POSIX-compliant. Strictly speaking, Linux is only the kernel; a distribution combines it with tools such as the GNU utilities to form a full OS.

### Distributions

Linux is open-source, so there are many Linux distributions ("distros"), each tailored for specific use cases, preferences, or hardware. Some of the most popular are:
- Ubuntu: User-friendly, with great community support. Widely used on desktops and servers.
- Debian: Known for stability and reliability. The base for many other distros, including Ubuntu.
- Alpine: Lightweight and security-focused. Commonly used in containers and minimal environments.
- Fedora: Ships the latest open-source technologies. Upstream of Red Hat Enterprise Linux (RHEL).
- CentOS: Was a free, RHEL-compatible distro. CentOS Linux reached end of life and was replaced by CentOS Stream, which sits upstream of RHEL. Rocky Linux and AlmaLinux are the main free RHEL-compatible alternatives.

### Shell

#### Bash Vs Shell

The first line of a script (the _shebang_) chooses the shell that runs it:
- `#!/bin/sh` uses the system's POSIX shell (e.g., `dash` on Debian/Ubuntu).
- `#!/bin/bash` uses Bash (Bourne Again SHell), a superset of `sh` with extra features.

Which one to use?
- Prefer `sh` for portability. It's standardized by POSIX, simpler, and available on every Unix-like system, even those without Bash (e.g., Alpine).
- Prefer `bash` when its features make the script simpler and safer, such as arrays, `[[ ]]` tests and `local` variables.

Follow the [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html), which recommends Bash for executable scripts.

#### `$PATH` environment variable

The `$PATH` environment variable holds a colon-separated list of directories where the shell looks for executables when you enter a command. The shell searches them from left to right.

```sh
# Add a directory to $PATH. WARNING: only valid in the current shell session
$ export PATH="$HOME/bin:$PATH"

# To make it permanent, add the export line to one of these files
$ vim ~/.profile         # User-specific, works for most shells
$ vim ~/.bashrc          # For bash users
$ vim ~/.zshrc           # For zsh users (macOS default)
$ sudo vim /etc/environment   # System-wide (Ubuntu). Takes 'PATH="..."' without 'export'
$ sudo vim /etc/paths.d/my_custom_path  # macOS, safest for system-wide changes. Takes one directory per line
$ sudo vim /etc/paths         # macOS, but may be overwritten by system updates

# Show executable path of a command
$ which COMMAND
```

#### Exit status

- `0`: success.
- `1`: catchall for general errors.
- `2`: misuse of shell built-ins (according to Bash documentation).
- `126`: permission problem or command is not an executable.
- `127`: command not found, possibly a problem with `$PATH` or a typo.
- `128+N`: terminated by signal _N_, e.g., `130` for Control-C (SIGINT) and `137` for `kill -9` (SIGKILL).
- `255`: exit status out of range. Exit codes wrap modulo 256, so `exit -1` returns `255` and `exit 256` returns `0`.

#### Output redirection

`>` overwrites the file and `>>` appends to it. Redirected output isn't shown in the terminal, while `tee` writes it to the file and also shows it. `&>` and `|&` are Bash features, not POSIX.

```sh
# Redirect standard output (stdout) to a file
$ COMMAND > output.txt   # Overwrite
$ COMMAND >> output.txt  # Append

# Redirect standard error (stderr) to a file
$ COMMAND 2> output.txt   # Overwrite
$ COMMAND 2>> output.txt  # Append

# Redirect both stdout and stderr to a file
$ COMMAND &> output.txt   # Overwrite
$ COMMAND &>> output.txt  # Append

# Copy stdout to a file, while still showing it in the terminal
$ COMMAND | tee output.txt           # Overwrite
$ COMMAND | tee --append output.txt  # Append

# Copy both stdout and stderr to a file, while still showing them in the terminal
$ COMMAND |& tee output.txt           # Overwrite
$ COMMAND |& tee --append output.txt  # Append
```

### Linux CLI cheatsheet

#### _Directory Operations_

```sh
# Make directory
$ mkdir DIR
$ mkdir -p PATH/TO/DIR  # Make all missing directories of path

# Remove directory
$ rmdir DIR  # Only works for empty directories
$ rm -rf DIR  # Remove contents recursively [-r] with force [-f] (never prompts questions)

# Listing files
$ ls -lasth  # Long listing format [-l], all files [-a], allocated size [-s], sort by modification time [-t], human-readable sizes [-h]

# Show path of current directory
$ pwd
```

#### _System operations_

```sh
# List all commands typed in the current terminal session
$ history

# Disk usage analysis
$ du -s -h PATH  # Summarize [-s] disk usage of PATH in human-readable [-h] format
$ df -h  # Show used and free space of each mounted file system
$ ncdu  # Interactively see which directories use the most disk space (install with 'apt install ncdu')

# Display hostname of the system
$ hostname

# Show the system clock, time zone and NTP (Network Time Protocol) synchronization status
$ timedatectl

# Show logged in users and what they are doing
$ w

# List all environment variables
$ env

# Remove environment variable
$ unset VARIABLE

# List all aliases. Aliases are custom shortcuts for commands
$ alias

# List users
$ cat /etc/passwd
```

#### _Networking_

```sh
# Transfer data to or from a server, using any of the supported protocols (HTTP, FTP, etc.)
$ curl -O URL  # Use [-O] to write output to a local file named like the remote file
# POST request with basic authentication
$ curl -X POST \
    -u USER:TOKEN \
    -H 'Content-Type: application/json' \
    -d '{"fruit": "apple"}' \
    URL

$ wget URL  # Download a file

# Show network interfaces and their IP addresses. Replaces the deprecated 'ifconfig'
$ ip addr
$ ip route  # Show the routing table. Replaces the deprecated 'route'

# Send ICMP echo requests to check network connectivity
$ ping DESTINATION

# List listening sockets: TCP [-t], UDP [-u], listening [-l], owning process [-p], numeric ports [-n]
$ ss -tulpn
$ netstat -tulpn  # Same, using the older netstat. Requires the deprecated net-tools package ('apt install net-tools')

# Query DNS name servers and troubleshoot DNS issues. DIG stands for Domain Information Groper
$ dig DOMAIN
$ nslookup DOMAIN  # Older alternative to dig

# Show the route (hops) packets take to a destination and the delay at each hop
$ traceroute DESTINATION
$ tracepath DESTINATION  # Similar to traceroute, but doesn't require root privileges

# Find the IP address of a hostname, or the hostname of an IP address (reverse lookup)
$ host HOSTNAME
$ host IP_ADDRESS

# Show the kernel's ARP (Address Resolution Protocol) table. Replaces the deprecated 'arp -n'
$ ip neigh
```

#### _User management_

```sh
# Add a new user
$ sudo adduser USERNAME

# Change password of user
$ sudo passwd USERNAME

# Allow a user to run commands with sudo
$ sudo usermod -a -G sudo USERNAME  # Append [-a] the user to the 'sudo' group [-G] ('wheel' on Fedora/RHEL)

# Safely edit sudo rules. visudo checks the syntax before saving, so a typo can't lock you out of sudo
$ sudo visudo -f /etc/sudoers.d/FILE  # E.g., add '%sudo ALL=(ALL) NOPASSWD:ALL' to stop asking the sudo group for a password (not recommended)
```

> [!TIP]
> For file encryption with GPG, see [Cryptography](../Security/Cryptography.md#gpg-cli-cheatsheet).

### APT Package manager

APT (Advanced Package Tool) is the package manager of Debian-based distros, such as Ubuntu. Other distros use alternatives such as DNF (Fedora/RHEL, successor of YUM) and Pacman (Arch Linux).
```sh
# Managing system packages
# update: refreshes the package index (the list of available packages) from the repositories enabled in the system
# upgrade: upgrades the packages installed on the system
# autoclean: deletes downloaded package files that can no longer be downloaded (use 'clean' to delete all of them)
# autoremove: removes packages that were installed as dependencies and are no longer needed
$ apt-get update; apt-get upgrade -y; apt-get autoclean; apt-get autoremove -y

$ apt install PACKAGE # Install package
$ apt remove PACKAGE  # Uninstall package, but it may leave some configuration files behind
$ apt purge PACKAGE   # Remove the package including all configuration files

# List packages
$ apt list --installed  # List installed packages
$ apt list --upgradeable  # List upgradeable packages
```

**Unattended upgrades** install security updates automatically. They are enabled by default on Ubuntu.
- Check if unattended upgrades are enabled on your system:
    1. Check the service status.
        ```sh
        $ systemctl status unattended-upgrades
        ```
    2. Check the `/etc/apt/apt.conf.d/20auto-upgrades` configuration file.
        ```conf
        APT::Periodic::Update-Package-Lists "1";
        APT::Periodic::Unattended-Upgrade "1";
        ```
- Useful options that can be enabled in the `/etc/apt/apt.conf.d/50unattended-upgrades` configuration file:
    ```conf
    Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
    Unattended-Upgrade::Remove-Unused-Dependencies "true";
    Unattended-Upgrade::Automatic-Reboot "true";
    Unattended-Upgrade::Automatic-Reboot-Time "00:00";
    ```

### OpenSSH

- Key pairs are stored in the `~/.ssh` directory.
- To log in with a key, the remote host must list your public key in its `~/.ssh/authorized_keys` file.
```sh
# Log in to a remote machine using SSH
$ ssh USERNAME@HOSTNAME
$ ssh USERNAME@HOSTNAME -i PRIVATE_KEY_FILE  # Provide an SSH private key
$ sshpass -p PASSWORD ssh USERNAME@HOSTNAME  # Use SSH Pass to authenticate using a password (not the best option)

# Generate SSH key pair. Saved inside the '~/.ssh/' directory by default
$ ssh-keygen  # Defaults to Ed25519
$ ssh-keygen -t ed25519 -C "YOUR_EMAIL"  # Uses EdDSA digital signature algorithm
$ ssh-keygen -t rsa -b 4096 -C "YOUR_EMAIL"  # Uses RSA algorithm

# SSH agent
$ eval "$(ssh-agent -s)"  # Start the SSH agent
$ ssh-add PRIVATE_KEY_FILE  # Add SSH private key to agent. Avoids having to specify the key file every time
$ ssh-add -l  # List private keys associated with the SSH agent
$ ssh-copy-id -i PUBLIC_KEY_FILE USERNAME@HOSTNAME  # Log in to the host (with a password or an existing key) and add the public key to its 'authorized_keys' file

# Copy files and directories with scp. It uses the SFTP protocol instead of the legacy SCP protocol
$ scp USERNAME@HOSTNAME:~/REMOTE/FILE LOCAL_FILE  # Copy file from remote to local
$ scp LOCAL_FILE USERNAME@HOSTNAME:~/REMOTE/DIR  # Copy file from local to remote
$ scp -r LOCAL_DIR USERNAME@HOSTNAME:~/REMOTE/DIR  # Copy directory from local to remote

# Install OpenSSH
$ apt install openssh-server  # Listens for incoming connection requests (usually on TCP port 22 on the host system) and responds to them
$ apt install openssh-client  # Establishes secure and authenticated SSH connections to SSH servers
```

#### _Port forwarding_

There are three types of port forwarding with SSH:
- **Local port forwarding**: connections from the SSH client are forwarded via the SSH server to a destination server. This is the most common type. For example, it lets you reach a site that your company firewall blocks.
- **Remote port forwarding**: connections from the SSH server are forwarded via the SSH client to a destination server. For example, it lets you connect from your SSH server to a computer on your company's intranet.
- **Dynamic port forwarding**: the SSH client acts as a SOCKS proxy. Connections from your programs are forwarded via the SSH server to any destination. For example, it lets you bypass a company firewall that blocks all web access. Each program must be configured to use the proxy, so for a few specific sites local port forwarding is usually simpler.

```sh
$ ssh -L LOCAL_PORT:DESTINATION_HOST:DESTINATION_PORT USERNAME@SSH_SERVER  # Local port forwarding
$ ssh -R REMOTE_PORT:DESTINATION_HOST:DESTINATION_PORT USERNAME@SSH_SERVER  # Remote port forwarding
$ ssh -D LOCAL_PORT USERNAME@SSH_SERVER  # Dynamic port forwarding (SOCKS proxy)
```

### systemd

#### _Manage services_

```sh
# Manage services using systemctl
$ systemctl start SERVICE  # Start
$ systemctl stop SERVICE  # Stop
$ systemctl restart SERVICE  # Restart
$ systemctl reload SERVICE  # Reload the service's configuration without restarting it (if supported)
$ systemctl list-units --type=service  # List services
$ systemctl --type=service --state=running  # List running services
$ systemctl list-unit-files --type=service --state=enabled  # List services that start on system boot
$ systemctl list-timers  # List scheduled timers
$ systemctl status SERVICE  # See status
$ systemctl show SERVICE  # Show properties of a service
$ systemctl enable SERVICE  # Start service on system boot
$ systemctl disable SERVICE  # Stop service from starting on system boot
$ systemctl daemon-reload  # Reload unit files after changing them

# Update hostname
$ hostnamectl set-hostname NAME
```

#### _System information_

```sh
$ systemctl list-dependencies  # Show a unit's dependencies
$ systemctl list-sockets  # List sockets
$ systemctl list-jobs  # View active systemd jobs

# See history of cron jobs
$ grep CRON /var/log/syslog
$ journalctl -u cron  # On systems without /var/log/syslog
```

#### _System management_

```sh
$ systemctl reboot  # Reboot the system
$ systemctl poweroff  # Power off the system
```

#### _Logging_

```sh
$ journalctl  # Show all collected log messages
$ journalctl -u SERVICE  # Show messages of a specific service
$ journalctl -k  # Show kernel messages
$ journalctl --list-boots  # See system boots

# Using logrotate
$ logrotate -dv /etc/logrotate.conf # Dry-run logrotate in verbose
$ logrotate -fv /etc/logrotate.conf # Force logrotate in verbose
$ cat /var/lib/logrotate/status # See last log rotations
```
