<div align="center">

# Lab 14: Jenkins CI/CD Pipeline

### Build, Test, Package and Publish a Java Application with Jenkins, Maven, Docker, Docker Hub and Nexus

![Jenkins](https://img.shields.io/badge/Jenkins-2.580.3-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-3.9.10-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-29.1.3-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nexus](https://img.shields.io/badge/Nexus-Repository-1B1C30?style=for-the-badge&logo=sonatype&logoColor=white)
![Git](https://img.shields.io/badge/Git-2.47.3-F05032?style=for-the-badge&logo=git&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)

![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)
![Tasks](https://img.shields.io/badge/Tasks-3%20of%203-blue?style=flat-square)
![Screenshots](https://img.shields.io/badge/Screenshots-10%20of%2010-blue?style=flat-square)

</div>

---

## At a Glance

| | |
|---|---|
| **Course** | DevOps (CS-649 Cloud DevOps) |
| **Instructor** | Sir Waqas Saleem |
| **Institution** | Fatima Jinnah Women University, Department of Computer Sciences |
| **Student** | Kiran Siddique |
| **Registration No.** | 2023-BCS-052 (Section A) |
| **GitHub** | [KiranSiddique](https://github.com/KiranSiddique) |
| **Docker Hub** | [kiransiddique/java-maven-app](https://hub.docker.com/r/kiransiddique/java-maven-app) |
| **Submission Date** | 1 January 2027 |

---

## What This Lab Builds

A fully automated pipeline. One click in Jenkins does everything below:

```
  Git push  ──▶  Jenkins  ──▶  Test  ──▶  Package  ──▶  Docker Image  ──▶  Docker Hub
                    │                                         │
                    └──────────────── load Groovy ────────────┴──▶  Nexus (private)
```

| Step | Tool | Result |
|:---:|---|---|
| 1 | Git and GitHub | Pipeline code lives in a branch |
| 2 | Jenkins | Reads `Jenkinsfile` and loads `script.groovy` |
| 3 | Maven | `mvn test` passes (1 test, 0 failures) |
| 4 | Maven | `mvn package` produces `java-maven-app-1.1.0-SNAPSHOT.jar` |
| 5 | Docker | Builds and tags `kiransiddique/java-maven-app:2.0` |
| 6 | Docker Hub and Nexus | Same image pushed to both registries |
| 7 | Multibranch Pipeline | Discovers every branch that has a `Jenkinsfile` |

---

## Progress

```
Task 1  Pipeline and Credentials        ████████████████████  100%   2 screenshots
Task 2  Build and Publish from Git      ████████████████████  100%   5 screenshots
Task 3  Multibranch Pipeline and Rescan ████████████████████  100%   3 screenshots
```

---

## What I Learned

<details open>
<summary><b>Pipeline as Code</b></summary>

- A **Declarative Jenkinsfile** in Git describes every stage, so the pipeline is versioned and reviewable.
- `load "script.groovy"` splits reusable logic into a separate file. Stages call it with `gv.functionName()`.
- The **Stage View** shows each stage's status, which makes failures quick to find.

</details>

<details open>
<summary><b>Continuous Integration</b></summary>

- `mvn test` runs before anything is packaged, so broken code stops the pipeline early.
- `mvn package` turns source code into a deployable JAR.
- A failed stage stops the run, and later stages are marked as skipped.

</details>

<details open>
<summary><b>Containers and Registries</b></summary>

- A Docker image is built from a `Dockerfile` and tagged with a name and version.
- One image can be published to several registries by adding a tag that points to each host.
- Nexus acts as a **private registry**. It is served over plain HTTP, so Docker must trust it through `insecure-registries`.

</details>

<details open>
<summary><b>Credentials and Security</b></summary>

- Secrets belong in **Jenkins Credentials**, never in code. The pipeline refers to them only by ID.
- `withCredentials` limits a secret to one block, and Jenkins masks it in logs.
- A Docker Hub **access token** is safer than a password because it can be revoked and limited.
- Access to `/var/run/docker.sock` is equal to root access on the host, so it must be restored after the lab.

</details>

<details open>
<summary><b>Multibranch Pipelines</b></summary>

- A Multibranch job scans a repository and creates one child pipeline for each branch that has a `Jenkinsfile`.
- The pattern `^$` in *Branch names to build automatically* stops automatic builds during indexing.
- A **rescan** adds new branches, such as `multibranch-scan-demo`, without changing the job.

</details>

---

## Tools and Technologies

| Category | Tool | Version | Role |
|---|---|---|---|
| Virtualisation | VMware Workstation | - | Runs the Ubuntu server |
| Operating system | Ubuntu Server | 24.04 | Hosts Jenkins and Nexus |
| CI/CD | Jenkins (Docker container) | 2.580.3 | Runs the pipelines on port 8000 |
| Pipeline language | Declarative Pipeline, Groovy | - | Stages and reusable functions |
| Plugins | Pipeline, Multibranch, Git, Credentials Binding | - | Pipeline, branch and secret support |
| Source control | Git and GitHub | 2.47.3 | Fork and branches |
| Build tool | Apache Maven | 3.9.10 | Test and package |
| Containers | Docker Engine and CLI | 29.1.3 | Build, tag and push |
| Public registry | Docker Hub | - | `kiransiddique/java-maven-app:2.0` |
| Private registry | Sonatype Nexus Repository | Community | `docker-hosted` on port 8007 |

---

## Architecture

```mermaid
flowchart LR
    A[GitHub fork<br/>complete-pipeline] -->|checkout| B[Jenkins<br/>port 8000]
    B --> C[init<br/>load script.groovy]
    C --> D[run test<br/>mvn test]
    D --> E[build jar<br/>mvn package]
    E --> F[build image<br/>docker build and tag]
    F --> G[deploy<br/>docker push]
    G --> H[(Docker Hub<br/>kiransiddique)]
    G --> I[(Nexus<br/>port 8007)]
```

---

## Steps Performed

<details>
<summary><b>Task 1: Pipeline and Registry Credentials</b></summary>

1. Created the Pipeline job `complete-pipeline` from the Jenkins dashboard.
2. Generated a Docker Hub access token named `jenkins-lab14` with Read and Write access.
3. Added two Global credentials:
   - `docker-hub-repo`: Docker Hub username and access token
   - `nexus-docker-repo`: Nexus username and password

**Screenshots:** `task1_complete_pipeline_job.png`, `task1_registry_credentials.png`

</details>

<details>
<summary><b>Task 2: Build and Publish from Git</b></summary>

1. Created branch `complete-pipeline` from `jenkins-jobs` in the fork.
2. Committed the root `Jenkinsfile` and `script.groovy`.
3. Confirmed `insecure-registries` in `/etc/docker/daemon.json` contains `192.168.232.131:8007`.
4. Configured the job to read from SCM, branch `*/complete-pipeline`, script path `Jenkinsfile`.
5. Resolved a Docker socket permission error (see Troubleshooting).
6. Ran **Build Now**. All stages passed, and `2.0` was pushed to both registries.

**Screenshots:** `task2_pipeline_scm_config.png`, `task2_maven_test_console.png`, `task2_pipeline_result.png`, `task2_dockerhub_tag.png`, `task2_nexus_tag.png`

</details>

<details>
<summary><b>Task 3: Multibranch Pipeline and Rescan</b></summary>

1. Created `my-multi-branch-pipeline` as a **Multibranch Pipeline**.
2. Added the Git branch source with *Discover branches*.
3. Set Build Configuration to *by Jenkinsfile*.
4. Added *Suppress automatic SCM triggering* with `^$`.
5. Scanned the repository and checked the scan log for `Jenkinsfile found`.
6. Created `multibranch-scan-demo` from `complete-pipeline`, rescanned, and confirmed both appear as child pipelines.

**Screenshots:** `task3_multibranch_git_source.png`, `task3_multibranch_scan_log.png`, `task3_multibranch_branch_list.png`

</details>

---

## Key Commands

```bash
# Find the Jenkins and Nexus containers and their ports
docker ps -a

# Confirm Jenkins mounts the Docker socket
docker inspect jenkins --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'

# Check socket ownership and the docker group
ls -l /var/run/docker.sock
getent group docker

# Check that Jenkins can reach Docker
docker exec jenkins docker version

# Restore socket permission after the lab
sudo chmod 660 /var/run/docker.sock
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `permission denied ... docker.sock` | Jenkins user is not in the `docker` group | Temporary `chmod` for the lab, then restore `660` |
| `Unable to find Jenkinsfile` | Branch has no `Jenkinsfile` at its root | Commit the file to that branch |
| `systemctl ... jenkins not found` | Jenkins runs in a container | Use `docker ps -a` |
| `Did not schedule build` in scan log | Suppressed by `^$` | Expected behaviour |
| Multibranch job shows *Definition* dropdown | Wrong job type (Pipeline, not Multibranch) | Delete and recreate as Multibranch Pipeline |

---

## Security Notes

- No passwords, tokens or secrets appear in code, logs or screenshots.
- The Docker socket permission was relaxed only for the lab and must be restored.
- The fork is public, so Git needs no credentials, and no secret is committed.

---

## Result

| Requirement | Status |
|---|:---:|
| Pipeline loaded from Git | ✅ |
| Maven tests run and JAR packaged | ✅ |
| `java-maven-app:2.0` in Docker Hub | ✅ |
| `java-maven-app:2.0` in Nexus | ✅ |
| Multibranch discovery and rescan | ✅ |
| Ten required screenshots | ✅ |
| Docker socket restored to `660` | ⬜ (after submission) |

---

## Conclusion

This lab takes an application from source code to a published container image in one pipeline run. Jenkins reads its instructions from Git, Maven tests and packages the code, Docker builds the image, and two registries store the same release under separate credentials. The Multibranch Pipeline then applies the same process to every branch automatically. The most valuable lesson came from troubleshooting: the Docker socket error showed how container isolation and Linux group membership control access in a CI/CD system.

---

<div align="center">

**Kiran Siddique** · 2023-BCS-052 · DevOps (CS-649) · Fatima Jinnah Women University

</div>
