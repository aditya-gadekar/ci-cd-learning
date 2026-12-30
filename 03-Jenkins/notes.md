# Jenkins: Fundamentals and Setup

## What it is
An open-source automation server that you host yourself. It is extended through plugins.

## Architecture
- **Controller:** web UI, configuration, scheduling.
- **Agent:** machine that runs builds.
- **Executor:** one build slot on a node.
- **Workspace:** directory where a job builds.
- **Plugin:** adds features such as Git or Pipeline.

Run builds on agents, not on the controller, for security and stability.

## Requirements
Current LTS releases need **Java 21 or 25** to run Jenkins (from 2.555.1). The JDK used to build your project can be different.

## Run it with Docker
```bash
docker run -d --name jenkins \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts-jdk21
```
Get the first admin password:
```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
Open `http://localhost:8080`, install the suggested plugins and create an admin user.

- Port 8080 is the web UI; 50000 is for inbound agents.
- The `jenkins_home` volume keeps jobs and settings when the container is replaced.

## Job types
| Type | Use |
|---|---|
| Freestyle | Simple jobs set up in the UI |
| Pipeline | Steps written as code |
| Multibranch Pipeline | A pipeline for each branch with a Jenkinsfile |

## Build triggers
- **Webhook:** GitHub notifies Jenkins on push. Jenkins must be reachable from GitHub.
- **Poll SCM:** Jenkins checks for changes on a schedule, e.g. `H/5 * * * *`.
- **Build periodically:** runs on time even without changes.
- **Manual:** *Build Now*.

`H` spreads jobs out so they do not all start together.

## Check yourself
1. What is the difference between an agent and an executor?
2. Why is a webhook better than polling?
