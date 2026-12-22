# Lab 12: Jenkins Freestyle CI, Maven Builds and Docker Image Publishing

**Student:** Kiran Siddique | **Registration No.:** 2023-BCS-052 | **Section:** A
**GitHub:** KiranSiddique | **Docker Hub:** kiransiddique
**Course:** DevOps (CS-649 Cloud DevOps) | **Instructor:** Sir Waqas Saleem
**Server:** Ubuntu, `192.168.232.131` | **Jenkins:** 2.580.3 (LTS, Docker)

---

## Overview

This lab sets up a Continuous Integration pipeline with Jenkins running in Docker. Jenkins builds a Java application
with Maven, runs its unit tests, packages it as a JAR, and then builds and publishes a Docker image. The work covers
tool configuration, job chaining, source checkout from GitHub, build automation, and container image publishing to
Docker Hub, with Nexus Repository set up as a second registry.

## Architecture

```
GitHub (java-maven-app)
        │  git fetch / checkout
        ▼
Jenkins (Docker, port 8000) ──► Maven 3.9.x ──► mvn test ──► mvn package ──► target/*.jar
        │                                                                   │
        │  docker build (host Docker engine via /var/run/docker.sock)       │
        ▼                                                                   ▼
java-maven-app:1.0 ──► Docker Hub  (docker.io/kiransiddique/java-maven-app:1.0)  ✔ published
        └──────────► Nexus docker-hosted (192.168.232.131:8007)  ◄ registry configured, push in progress
```

## Tools and Technologies

| Area | Tool / Technology |
|---|---|
| CI server | Jenkins LTS in Docker, named volume `jenkins_home` |
| Build tool | Apache Maven 3.9.x (`maven-3` tool) |
| Runtime tooling | Node.js and npm (installed in the Jenkins container, NodeJS plugin `my-nodejs`) |
| Source control | Git, GitHub repository `java-maven-app` |
| Containers | Docker Engine on Ubuntu, Docker CLI mounted into Jenkins |
| Registries | Docker Hub (public), Nexus Repository Community Edition (`docker-hosted`) |
| Credentials | Jenkins Credentials Binding (Docker Hub access token, Nexus admin) |

## Task Summary

### Task 1: Jenkins installation and setup
- Started the `jenkins/jenkins:lts` container with host port **8000** mapped to 8080 and agent port **50000**.
- Used a named volume `jenkins_home` so that jobs, settings and workspaces survive container recreation.
- Located the initial administrator password in the container and on the host volume path
  `/var/lib/docker/volumes/jenkins_home/_data/secrets`, then completed the setup wizard with suggested plugins.
- Reviewed Manage Jenkins (system, security, plugins) and the four job types: Freestyle, Pipeline, Multibranch, Folder.

### Task 2: Maven and Node.js configuration
- Registered the Maven installation **`maven-3`** (Install automatically from Apache, 3.9.x).
- Installed the **NodeJS plugin** and configured the **`my-nodejs`** installation.
- Installed Node.js and npm inside the running Jenkins container from the NodeSource repository and verified both
  with `node --version` and `npm --version`.

### Task 3: Freestyle jobs and job chaining
- **1st-Job**: invoked the Maven `--version` goal and then an Execute shell step printing `npm --version`.
- **2nd-Job**: printed the Node.js version from a shell step.
- Configured 1st-Job with *Build other projects → 2nd-Job* and **Trigger only if build is stable**. A successful 1st-Job
  run starts 2nd-Job automatically, confirmed in the 2nd-Job console (`Started by upstream project "1st-Job"`).

### Task 4: Git checkout
- Created **Pull-Repo** with the Git repository `https://github.com/WaqasSaleem47/java-maven-app.git`.
- Verified the checkout in the console (`git fetch`, `git checkout`, branch selection) and the build records under
  `jobs/Pull-Repo/builds/`.
- Inspected the workspace under `workspace/Pull-Repo/`, where `pom.xml` and `src/` are present.

### Task 5: Script execution and Maven build
- Switched the branch specifier to `*/jenkins-jobs`, then ran `freestyle-build.sh` with `chmod +x` and execution.
- Added an Invoke top-level Maven targets step for **`test`**: AppTest ran with `Tests run: 1, Failures: 0, Errors: 0`.
- Added a second Maven step for **`package`**: built `target/java-maven-app-1.1.0-SNAPSHOT.jar` with BUILD SUCCESS.
- Verified the JAR in the workspace `target/` directory from inside the container.

### Task 6: Docker image build and Docker Hub publishing
- Recreated the Jenkins container with `/var/run/docker.sock` and the Docker CLI mounted, so that Jenkins jobs use
  the host Docker engine.
- Built the image **`java-maven-app:1.0`** from the Dockerfile, which copies the packaged JAR into the image
  (`Successfully built` and `Successfully tagged` in the console).
- Created the public Docker Hub repository **`kiransiddique/java-maven-app`** and a Read & Write access token.
- Bound the token in Jenkins with Username and password (separated), using `USERNAME` and `PASSWORD`, and pushed
  `kiransiddique/java-maven-app:1.0` with `docker login --password-stdin`.
- Result: Docker Hub shows tag **1.0**, digest `sha256:8585f58e5eae3676122e8dafd01693e5fc76d7f9182729745b9480e51d8a927c`.

### Task 7: Nexus registry (in progress)
- Confirmed the Nexus container from Lab 06 is running with ports **8006** (web UI) and **8007** (Docker registry).
- Created the **docker-hosted** repository with the HTTP connector on port 8007.
- Activated the **Docker Bearer Token Realm** in Security → Realms.
- Configured `/etc/docker/daemon.json` with `insecure-registries` for `192.168.232.131:8007` and restarted Docker.
- Added a second Jenkins binding (`NEXUS_USERNAME` / `NEXUS_PASSWORD`) and the Nexus tag, login and push steps to the build.
- **Current status:** the final push to port 8007 is still being completed. The login to the registry returns
  `401 Unauthorized` in the latest builds, and this is being investigated. The Nexus screenshots will be added once
  the push succeeds.

## Troubleshooting Highlights

| Problem | Cause | Resolution |
|---|---|---|
| `mvn: No such file or directory` in the package step | Maven version not selected in that step | Selected the `maven-3` installation in the step |
| `permission denied` on `/var/run/docker.sock` | Jenkins user has no access to the host Docker socket | Mounted the socket and CLI; set socket permission for the lab |
| `chmod: Operation not permitted` inside container | Socket is a bind mount, `chmod` must run on the host | Ran the permission change on the Ubuntu host |
| `docker login` used the wrong user | Build step referenced the Docker Hub variable for Nexus | Used the `NEXUS_USERNAME` / `NEXUS_PASSWORD` variables |
| Nexus repository list empty / no permission | Logged in as a user without repository admin rights | Signed in as the `admin` user |
| Nexus login `401` | Docker Bearer Token Realm inactive | Moved the realm to Active and saved |

## Security Notes
- No passwords, tokens or credentials are stored in this repository or in any screenshot. Credentials were entered
  only through Jenkins' credential store or at the password prompt.
- The Docker socket permission and the HTTP registry entry are lab-only settings and should be reverted after the lab
  (`sudo chmod 660 /var/run/docker.sock`, and remove the insecure-registries entry).

## Screenshot Index (`screenshots/`)

| Task | Files |
|---|---|
| 1 | `task1_jenkins_running.png`, `task1_jenkins_volume.png`, `task1_jenkins_dashboard.png` |
| 2 | `task2_jenkins_maven.png`, `task2_jenkins_nodejs_plugin.png`, `task2_jenkins_nodejs_tool.png`, `task2_nodejs_versions.png` |
| 3 | `task3_maven_console.png`, `task3_npm_console.png`, `task3_downstream_trigger.png`, `task3_nodejs_console.png` |
| 4 | `task4_pull_repo_git_config.png`, `task4_pull_repo_console.png`, `task4_pull_repo_build_files.png`, `task4_pull_repo_workspace.png` |
| 5 | `task5_freestyle_script_console.png`, `task5_maven_test_console.png`, `task5_maven_package_console.png`, `task5_maven_jar.png` |
| 6 | `task6_redis_image.png`, `task6_docker_build_console.png`, `task6_java_maven_image.png`, `task6_dockerhub_tag.png` |
| 7 | Nexus push console and Nexus tag view, to be added after the push succeeds |

## Repository Contents

| Item | Description |
|---|---|
| `README.md` | This document |
| `Lab12_Solution.pdf` | Step-by-step lab report with captions for every screenshot |
| `screenshots/` | Evidence images, named as listed above |
| `assets/` | Jenkins setup examples provided with the lab |
