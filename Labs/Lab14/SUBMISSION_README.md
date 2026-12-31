# Lab 14: Jenkins CI/CD Pipeline with Maven, Docker Hub and Nexus

| | |
|---|---|
| **Course** | DevOps (CS-649 Cloud DevOps) |
| **Instructor** | Sir Waqas Saleem |
| **Institution** | Fatima Jinnah Women University, Department of Computer Sciences |
| **Student** | Kiran Siddique |
| **Registration No.** | 2023-BCS-052 (Section A) |
| **GitHub username** | KiranSiddique |
| **Docker Hub username** | kiransiddique |
| **Submission folder** | `DevOps/Labs/Lab14` |

---

## 1. What This Lab Is About

Lab 14 turns a Java application into an automated delivery pipeline. Every time the pipeline runs, Jenkins:

1. Reads the pipeline definition from Git, not from the Jenkins web form.
2. Loads reusable Groovy functions from a second file in the same branch.
3. Runs the unit tests with Maven.
4. Packages the application as a JAR.
5. Builds a Docker image and tags it `2.0`.
6. Pushes the same image to two registries, Docker Hub and a private Nexus registry, each with its own credential.

The lab then shows how Jenkins discovers pipelines automatically across every branch of a repository using a **Multibranch Pipeline**.

---

## 2. What I Learned

### Pipeline as Code
- A Declarative `Jenkinsfile` stored in Git describes the stages, so the pipeline is versioned, reviewed and reproducible.
- `load "script.groovy"` lets the team keep reusable logic in a separate file and call it from stages with `gv.functionName()`.
- Every stage can be inspected in the Stage View, which makes failures easy to locate.

### Continuous Integration Basics
- `mvn test` runs the unit tests before anything is packaged or published, so broken code stops early.
- `mvn package` turns the source into a deployable artifact (`java-maven-app-1.1.0-SNAPSHOT.jar`).
- A failed stage stops the pipeline, and later stages are marked as skipped.

### Containers and Registries
- A Docker image is built from the `Dockerfile` in the repository and tagged with a name and version (`kiransiddique/java-maven-app:2.0`).
- A registry stores images. The same image can be published to more than one registry by adding a second tag that points to a different host.
- Nexus Repository acts as a private registry. Because it is served over plain HTTP on port 8007, Docker must trust that address through the `insecure-registries` setting.

### Credentials and Security
- Secrets belong in Jenkins Credentials, not in code. The pipeline references them by ID (`docker-hub-repo`, `nexus-docker-repo`).
- `withCredentials` exposes a secret only inside a block. Jenkins masks the value in logs.
- A Docker Hub **personal access token** is safer than a password because it can be revoked and scoped.
- Access to the Docker socket is effectively root access on the host, so it must be limited and restored after the lab.

### Multibranch Pipelines
- A Multibranch Pipeline scans a repository, finds each branch with a `Jenkinsfile`, and creates one child job per branch.
- Branch Sources, Behaviours and Property strategy control what is discovered and how it is built.
- The `^$` pattern in "Branch names to build automatically" stops automatic builds during indexing, so publishing does not run for every branch.
- A **rescan** picks up new branches, such as `multibranch-scan-demo`, without changing the job configuration.

### Troubleshooting Skills Practised
- Reading console output line by line to find the failing command.
- Separating a Jenkins configuration problem from a Docker permission problem.
- Using `docker inspect`, `ls -l` and `getent group` to confirm mounts, ownership and group membership.
- Recovering a lost local administrator login without losing the Jenkins data volume.

---

## 3. Tools and Technologies Used

| Category | Tool | Version | Purpose in this lab |
|---|---|---|---|
| Operating system | Ubuntu Server (VMware Workstation) | 24.04 | Host for Jenkins and Nexus containers |
| Virtualisation | VMware Workstation | - | Runs the Ubuntu VM |
| CI/CD server | Jenkins (container) | 2.580.3 | Runs the pipelines on port 8000 |
| Pipeline language | Declarative Pipeline and Groovy | - | Defines stages and reusable functions |
| Pipeline plugins | Pipeline, Pipeline: Multibranch, Git, Credentials Binding | - | Load, branch and secret support |
| Source control | Git and GitHub | Git 2.47.3 | Hosts the fork and its branches |
| Build tool | Apache Maven | 3.9.10 | Runs `mvn test` and `mvn package` |
| Language and framework | Java with Spring Boot repackaging | - | The application being built |
| Containerisation | Docker Engine and Docker CLI | 29.1.3 | Builds, tags and pushes the image |
| Public registry | Docker Hub | - | Stores `kiransiddique/java-maven-app:2.0` |
| Private registry | Sonatype Nexus Repository (Community) | latest | Stores the same image on port 8007 |
| Terminal and editing | Ubuntu terminal, GitHub web editor | - | Commands and file commits |
| Documentation | Markdown, Pandoc | - | This report and its PDF |

---

## 4. Architecture

```
  GitHub fork (complete-pipeline)                 Jenkins container (port 8000)
  +------------------------------+               +-----------------------------------+
  | Jenkinsfile                  |  checkout     | init (load script.groovy)         |
  | script.groovy                +-------------> | run test  (mvn test)              |
  | pom.xml, src/, Dockerfile    |               | build jar (mvn package)           |
  +------------------------------+               | build image (docker build / tag)  |
                                                 | deploy (docker login / push)      |
                                                 +----------+------------+-----------+
                                                            |            |
                                             push :2.0      |            |  push :2.0
                                                            v            v
                                                  +-----------------+ +------------------+
                                                  | Docker Hub      | | Nexus (port 8007)|
                                                  | kiransiddique/  | | docker-hosted    |
                                                  | java-maven-app  | | java-maven-app   |
                                                  +-----------------+ +------------------+
```

---

## 5. Steps Performed

### Task 1: Create the Pipeline and Registry Credentials

1. **Create the job.** From the Jenkins dashboard, select *New Item*, name it `complete-pipeline`, choose *Pipeline*, save.
2. **Create a Docker Hub token.** In Docker Hub, open *Account Settings → Personal access tokens*, generate a token named `jenkins-lab14` with *Read & Write* access.
3. **Add the credentials.** In *Manage Jenkins → Credentials → System → Global credentials*, add:
   - `docker-hub-repo`: username `kiransiddique`, password = the access token.
   - `nexus-docker-repo`: username `admin`, password = the Nexus password.

**Screenshots:** `task1_complete_pipeline_job.png`, `task1_registry_credentials.png`

### Task 2: Build and Publish from Git

4. **Create the branch.** In the fork, select `jenkins-jobs`, then create `complete-pipeline` from it. Remove any stray file created by mistake.
5. **Commit the Jenkinsfile.** Replace the root `Jenkinsfile` with the Declarative pipeline (see the solution report, Appendix A).
6. **Commit script.groovy.** Add the four functions (`runTest`, `buildJar`, `buildImage`, `deployApp`) and end the file with `return this`.
7. **Check the Docker daemon.** Confirm `/etc/docker/daemon.json` lists `192.168.232.131:8007` under `insecure-registries`.
8. **Configure the job.** In `complete-pipeline → Configure → Pipeline`, choose *Pipeline script from SCM*, Git, the fork URL, credentials `- none -`, branch `*/complete-pipeline`, script path `Jenkinsfile`.
9. **Fix socket access for the lab.** Build #1 failed in the `build image` stage with `permission denied` on `/var/run/docker.sock`. Confirm the mount with `docker inspect jenkins`, then allow the lab session to use the socket:
   ```bash
   sudo chmod 666 /var/run/docker.sock
   docker exec jenkins docker version
   ```
10. **Build now.** Select *Build Now*. Build #2 passed every stage. Check the Console Output and the Stage View.
11. **Verify both registries.** Open Docker Hub and the Nexus `docker-hosted` browser to confirm tag `2.0`.

**Screenshots:** `task2_pipeline_scm_config.png`, `task2_maven_test_console.png`, `task2_pipeline_result.png`, `task2_dockerhub_tag.png`, `task2_nexus_tag.png`

### Task 3: Multibranch Pipeline and Rescan

12. **Create the job.** Select *New Item*, name it `my-multi-branch-pipeline`, choose *Multibranch Pipeline*. (Make sure the Pipeline type is not chosen by mistake; the Multibranch form shows Branch Sources, not a Definition dropdown.)
13. **Add the Git source.** Under *Branch Sources → Add source → Git*, enter the fork URL, credentials `- none -`, keep *Discover branches*.
14. **Set the build configuration.** Mode *by Jenkinsfile*, script path `Jenkinsfile`.
15. **Suppress automatic builds.** Under *Property strategy*, add *Suppress automatic SCM triggering*, and set *Branch names to build automatically* to `^$`.
16. **Save and scan.** Save, then open *Scan Multibranch Pipeline Log* and confirm `Jenkinsfile found` for each branch.
17. **Create a new branch.** In GitHub, create `multibranch-scan-demo` from `complete-pipeline`.
18. **Rescan.** Select *Scan Multibranch Pipeline Now*, then confirm both `complete-pipeline` and `multibranch-scan-demo` appear as child pipelines.

**Screenshots:** `task3_multibranch_git_source.png`, `task3_multibranch_scan_log.png`, `task3_multibranch_branch_list.png`

---

## 6. Key Commands

```bash
# Locate Jenkins and Nexus containers and their ports
docker ps -a

# Confirm Jenkins mounts the Docker socket
docker inspect jenkins --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'

# Check socket ownership and group membership
ls -l /var/run/docker.sock
getent group docker

# Check the insecure registry setting
cat /etc/docker/daemon.json

# Retrieve the initial Nexus admin password (only if needed)
docker exec nexus cat /nexus-data/admin.password

# After the lab: restore the socket permission
sudo chmod 660 /var/run/docker.sock
```

---

## 7. Problems Faced and How They Were Solved

| # | Problem | Cause | Solution |
|---|---|---|---|
| 1 | Jenkins login forgotten | Local account password not recorded | Reset through the Jenkins user configuration, then security re-enabled |
| 2 | `systemctl status jenkins` not found | Jenkins runs as a container | Used `docker ps -a` and port 8000 |
| 3 | Stray file named `complete-pipeline` on `jenkins-jobs` | File created instead of a branch | Deleted the file and created the branch correctly |
| 4 | Pasted pipeline printed a password | An unrelated snippet echoed a credential | Rejected it and used the Lab 14 Jenkinsfile |
| 5 | `permission denied` on Docker socket | Jenkins user not in the `docker` group | Relaxed socket permission for the lab, to be restored |
| 6 | Multibranch job created as a regular Pipeline | Wrong job type selected | Deleted and recreated as Multibranch Pipeline |

---

## 8. Security Notes

- No passwords, tokens or secret values appear in code, logs or screenshots.
- Docker socket access is equivalent to root on the host. It was limited to the lab session and must be restored with `sudo chmod 660 /var/run/docker.sock`.
- The fork is public, so Git needs no credentials, and nothing secret is committed to it.

---

## 9. Result Summary

| Requirement | Result |
|---|---|
| Pipeline job created and loaded from Git | Done |
| Maven tests run and JAR packaged | Done |
| Image `java-maven-app:2.0` pushed to Docker Hub | Done |
| Image `java-maven-app:2.0` pushed to Nexus | Done |
| Multibranch Pipeline discovers branches and rescans | Done |
| Ten required screenshots | Done |

---

## 10. Conclusion

Lab 14 shows the full path from source code to published container image. Jenkins reads its instructions from Git, Maven checks and packages the code, Docker turns it into an image, and two registries store the same release under separate credentials. The Multibranch Pipeline then extends the same approach to every branch automatically. The most valuable part was troubleshooting: the Docker socket permission error taught how container isolation and Linux group membership control access.

---

*Prepared by Kiran Siddique (2023-BCS-052), DevOps (CS-649), Fatima Jinnah Women University.*
