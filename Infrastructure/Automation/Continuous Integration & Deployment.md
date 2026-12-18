<h1 align='center'>Continuous Integration & Deployment</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

Continuous Integration, Delivery and Deployment (CI/CD) are practices that speed up software releases by automating repetitive tasks and shortening feedback loops. They are one of the foundations of [DevOps](../../Development/Methodologies.md#devops).

## Continuous Integration Vs Delivery Vs Deployment

1. _Continuous Integration_: developers merge their changes into a shared branch often, and each change is automatically built and tested. If something breaks, there are only a few changes to look through to find the cause, and developers fix it while the context is still fresh. This stage can also run static code analysis tools, such as SonarQube, to check code quality and find obvious security vulnerabilities.
2. _Continuous Delivery_: extends continuous integration by automatically deploying each successful build to the **pre-production** environments, with confidence in its quality growing at every stage. These can include testing environments for security, load and performance tests, sandbox environments where support and sales teams learn about new features, and acceptance environments where QA and product teams check that changes work as intended. The release to production is still a manual decision.
3. _Continuous Deployment_: every build that passes all previous stages is automatically released to **production**. This gives the team fast feedback on how changes behave in the real world. The risk is that a bug missed by the tests reaches users, so teams must monitor the system closely, especially right after a release, to catch issues before users notice them (see [Monitoring](../Observability/Monitoring.md)).

## Pipeline Triggers

| Trigger | Runs the pipeline when... | GitHub Actions (`on:`) | GitLab CI/CD (`CI_PIPELINE_SOURCE`) |
| ------- | ------------------------- | ------------------------ | ------------------------------------- |
| Push | Commits are pushed to a branch. | `push` | `push` |
| Pull/merge request | A pull/merge request is opened or updated. | `pull_request` | `merge_request_event` |
| Tag/release | A tag is pushed or a release is published. | `push` (`tags:`), `release` | `push` (with `CI_COMMIT_TAG` set) |
| Schedule | A cron schedule fires (e.g., nightly builds). | `schedule` | `schedule` |
| Manual | Someone starts it from the UI. | `workflow_dispatch` | `web` |
| Another pipeline | Another pipeline finishes or triggers it. | `workflow_run` | `pipeline`, `parent_pipeline` |
| API/webhook | An external system calls the API. | `repository_dispatch` | `api`, `trigger` |

Pull/merge request pipelines are the main CI gate: they test changes before they're merged, and branch protection rules can block the merge until they pass.

## Releasing to Production

### Deployment Strategies

- **Blue/Green Deployment** (zero downtime): two identical environments run side by side. _Blue_ serves the current version while the new version is deployed to _green_. Once green is verified, the traffic is switched to it (e.g., at the load balancer). Rolling back only means switching the traffic back to blue, but running two environments doubles the infrastructure cost during the release. A canary deployment can be done first, followed by a blue/green rollout.
- **Rolling Deployment** (zero downtime): instances are replaced with the new version a few at a time, until all of them are updated. It needs no extra environment, but both versions serve traffic during the rollout, so they must be compatible, and rolling back takes as long as rolling forward. It's the default strategy for Kubernetes Deployments (see [Container Orchestration](../Containerization/Container%20Orchestration.md#kubernetes-objects)).
- **Canary Deployment**: the new version is first released to a small share of users or traffic (e.g., 5%). If its error rate and latency stay healthy, the share is gradually increased until it serves everyone. Otherwise, it's rolled back, having affected only a few users.
- **Hot Deployment**: new code is loaded into a running application server without restarting it (e.g., replacing a WAR file in Tomcat). It avoids restart downtime, but can leave the application in an inconsistent state or leak memory, so it's mostly used in development.
- **Feature Flags** (or toggles): new code is deployed switched off, and is turned on at runtime for chosen users, without a new deployment. This separates _deploying_ code from _releasing_ a feature, and turning a flag off is the fastest rollback. Old flags must be removed, or they pile up as technical debt.

### Push Vs Pull-based Deployment

- **Push-based**: the pipeline deploys to the target, for example by running `kubectl apply` or a deploy script. It's simple, but the CI system needs credentials to every environment.
- **Pull-based** (**GitOps**): the desired state of each environment is stored in a Git repository. An agent running inside the target, such as Argo CD or Flux for Kubernetes, watches the repository and applies any change. The pipeline only updates Git, so it needs no credentials to the environment. The agent also reverts manual changes ([drift](./Infrastructure%20as%20Code.md#state-and-drift)), and every deployment is a Git commit that can be reviewed and reverted.

### Fixing Production Bugs

- **Hotfix**: a small, urgent fix released quickly to correct a bug in production, usually outside of the regular release cycle.
- **Rollback**: redeploying the previous working version while the bug is fixed.

## Pipeline Performance Metrics

- **Code coverage**: the percentage of code exercised by automated tests. Automated tests should cover most of the code, so that QA engineers can focus on exploratory testing and on defining new test cases.
- **Build duration**: the time taken to complete the stages of the automated pipeline.
- **Test pass rate**: the percentage of test cases that passed for a given build.
- **Time to fix tests**: the time between a build reporting a failed test and the same test passing in a later build. It shows how quickly the team responds to issues found by the pipeline.

### DORA metrics

The four metrics from Google's DevOps Research and Assessment (DORA) program are the standard way to measure a team's delivery performance:
- **Deployment frequency**: how often the team deploys to production.
- **Lead time for changes**: the time from a commit to that commit running in production.
- **Change failure rate**: the percentage of deployments that cause a failure in production.
- **Failed deployment recovery time**: how long it takes to recover from a failed deployment.

The first two measure speed and the last two measure stability. High-performing teams do well on both.

## Tools

Popular CI/CD tools include [GitHub Actions](#github-actions), [Jenkins](#jenkins), GitLab CI/CD, Azure DevOps and CircleCI.

### GitHub Actions

GitHub Actions is the CI/CD platform built into GitHub. Unlike [Jenkins](#jenkins), there's no server to maintain: pipelines run on runners hosted by GitHub, or on our own _self-hosted_ runners.

- **Workflow**: a pipeline, defined in a YAML file inside the repository's `.github/workflows/` folder.
- **Event**: what triggers the workflow, set with `on:` (see [Pipeline Triggers](#pipeline-triggers)).
- **Job**: a set of steps that run on the same runner. Jobs run in parallel by default; `needs:` makes a job wait for others.
- **Step**: either a shell command (`run:`) or an action (`uses:`).
- **Action**: a reusable step, such as checking out the code or installing a JDK. Thousands are shared on the GitHub Marketplace.
- **Runner**: the machine that executes a job (e.g., `ubuntu-latest`, `windows-latest`, `macos-latest`).
- **Secrets**: encrypted values, such as API tokens, read with `${{ secrets.NAME }}`. GitHub masks them in the logs.
- **Environments**: deployment targets (e.g., `staging`, `production`) with their own secrets and protection rules, such as requiring a reviewer's approval before a job runs.

#### _Workflow example_

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

# Least privilege: the GITHUB_TOKEN can only read the repository
permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@VERSION
      - uses: actions/setup-java@VERSION
        with:
          distribution: temurin
          java-version: 'JAVA_VERSION'
          cache: maven
      - name: Build and test
        run: mvn --batch-mode verify

  deploy:
    needs: build  # Only runs if the build job succeeds
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production  # Waits for the environment's protection rules
    steps:
      - uses: actions/checkout@VERSION
      - name: Deploy
        run: ./deploy.sh
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
```

Since actions are code from other repositories, a compromised action can steal secrets. Pin third-party actions to a full commit SHA instead of a tag, which can be moved to point to different code, and grant each workflow only the `permissions:` it needs. This repository's own [README workflow](../../.github/workflows/readme-auto-update.yml) follows both rules.

### Jenkins

Jenkins is an open source automation server that lets developers build, test and deploy their software using pipelines. It can automate any task, not only code pipelines, such as running Bash and Python scripts or Ansible playbooks.

Jenkins provides a web UI to create jobs and configure them, such as their Source Control Management (SCM), pre/post build actions and build triggers. Jobs can run on demand with the click of a button, or be triggered automatically, for example by webhooks.

#### Running Jenkins system

Jenkins is mostly written in Java. It can run as a standalone WAR file or inside a Java application server such as Tomcat. Either way, it serves a web UI and a REST API.

A common way to run Jenkins is with Docker, using the official `jenkins/jenkins` image from Docker Hub. The `lts` tags contain the current Long-Term Support (LTS) release, which is the one recommended for production. The image doesn't include the Docker CLI, so pipelines that run `docker` commands need a custom image.

The Blue Ocean plugin used to be the recommended pipeline UI, but it's deprecated and no longer receives security fixes. The **Pipeline Graph View** plugin is its replacement for visualizing pipelines.

##### _Custom Jenkins Docker image_

```dockerfile
FROM jenkins/jenkins:lts
# Add the Docker CLI, so that pipelines can run docker commands
COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker
# Install plugins for Docker pipelines and pipeline visualization
RUN jenkins-plugin-cli --plugins docker-workflow pipeline-graph-view
```

```sh
# Build the custom image
$ docker build -t myjenkins:TAG .

# Run Jenkins, exposing the web UI (8080) and the port used by inbound agents (50000)
$ docker run -d -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home myjenkins:TAG
```

The Docker CLI still needs access to a Docker daemon, such as the host's socket (`/var/run/docker.sock`) mounted into the container, or a separate `docker:dind` container.

<p align="center">
  <img alt="Jenkins controller and agents" src="https://user-images.githubusercontent.com/47757441/222973544-9780c963-3e02-4c08-94d2-4b33ceafd99f.png" width="350">
</p>

- Jenkins only runs on the Java versions listed in its [Java support policy](https://www.jenkins.io/doc/book/platform-information/support-policy-java/), which drops older versions over time.
- SSH should also be installed, since the **controller** (formerly called _master_) usually connects to agents over SSH.
- Agents are the workhorses that run the builds, so they need the build tools installed (e.g., JDK, Node.js, Docker).

#### Setting up agents

**Menu**: _Dashboard :arrow_right: Manage Jenkins :arrow_right: Nodes_ (permanent agents) or _Clouds_ (cloud agents).
- _Permanent Agent_: a dedicated machine (physical, VM or container) that stays connected to the controller. Either the controller connects to it over SSH, or the agent connects to the controller itself (_inbound agent_). We configure its number of executors, its working directory (_remote root directory_) and its labels, which pipelines use to choose where to run.
- _Cloud Agent_: a temporary agent that a cloud plugin (e.g., Docker, Kubernetes, Amazon EC2) creates on demand when builds are queued, and removes when it's idle. Capacity follows the load, and we only pay for agents while they run.

Things to consider when setting up cloud agents:
- The node's CPU and memory.
- The Docker image the agent is based on, and the libraries the builds need.
- Cloud permissions. Does the job communicate with other cloud services?
- The network security group assigned to the agent, if its network traffic must be restricted.
- Logging configuration. Where should the logs go?

#### Pipeline syntax

A Pipeline can be defined in one of the following ways:
- In the classic UI: typing the Pipeline script directly in the job's configuration.
- In Source Control (SCM): writing a `Jenkinsfile` and committing it to the project's repository.

The syntax is the same in both cases, but the best practice is to use a `Jenkinsfile`, so that the pipeline is versioned and reviewed like any other code.

- **Scripted**:
    - Written in Groovy, with full access to Groovy and to the Java Development Kit (JDK) APIs.
    - Very flexible, but usually more complex than declarative pipelines.
    - Can lead to unstable pipeline code that is hard to read and maintain.
- **Declarative**:
    - A stricter, predefined structure.
    - Easy to read.
    - The recommended choice for most CI/CD pipelines.

##### _Jenkinsfile - Declarative pipeline_

```groovy
pipeline {
    agent { label 'docker-agent-alpine' }  // Agent configured with Docker installed
    environment {
        // It is a good practice to generate an Access Token in Docker Hub and use it as the password
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-credentials')

        // Setting an environment variable dynamically using returnStdout
        A_ENV_VARIABLE = """${sh(
                returnStdout: true,
                script: 'echo "A value"'
            ).trim()}"""
    }

    stages {
        stage('Build') {
            steps {
                // Use the current build number as the Docker image tag
                sh 'docker build -t user/image_repo:$BUILD_NUMBER .'
            }
        }
        stage('Test') {
            options {  // Avoid the pipeline hanging forever using timeouts
                timeout(time: 5, unit: 'MINUTES')
            }
            steps {
                // Run the NPM tests inside the built image. No '-it', since pipelines have no TTY
                sh 'docker run --rm user/image_repo:$BUILD_NUMBER npm run test'
            }
        }
        stage('Package') {  // Log in & push the image to Docker Hub
            steps {
                // DOCKERHUB_CREDENTIALS => DOCKERHUB_CREDENTIALS_PSW=password; DOCKERHUB_CREDENTIALS_USR=user
                sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'
                sh 'docker push user/image_repo:$BUILD_NUMBER'
            }
        }
        stage('Deployment') {
            when {
                expression {
                    // The result would be UNSTABLE if, for example, test reports had failures
                    currentBuild.currentResult == 'SUCCESS'
                }
            }
            steps {
                echo 'Deploying...'
            }
        }
    }
    post {
        always {
            sh 'docker logout'
        }
    }
}
```

The top-level `agent` tells Jenkins to allocate an executor and a workspace for the entire Pipeline, on an agent that matches the given label.

**Never** use Groovy string interpolation (double quotes) with credentials. Groovy would insert the secret into the command before it runs, which can leak it, for example in the build log or the process list. Use single quotes instead, so that the shell expands the variable, as in the `Package` stage above.

