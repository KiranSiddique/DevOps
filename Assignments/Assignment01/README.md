<div align="center">

# 🐳 DevOps with Docker

### From a single container to a multi-service, registry-backed deployment

**Kiran Siddique** · Reg. No. **2023-BCS-052** · Section A
Fatima Jinnah Women University · Dept. of Computer Sciences
Course: **DevOps (CS-649 Cloud DevOps)** · Instructor: **Sir Waqas Saleem**

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?logo=ubuntu&logoColor=white)

</div>

---

## 📖 Table of Contents

1. [About This Repository](#-about-this-repository)
2. [Learning Journey at a Glance](#-learning-journey-at-a-glance)
3. [Lab Environment](#-lab-environment)
4. [Lab 10: Docker Compose](#-lab-10-docker-compose)
5. [Lab 11: Docker Hub and Nexus Registries](#-lab-11-docker-hub-and-nexus-registries)
6. [Assignment 01: Multi-Container Web Application](#-assignment-01-multi-container-web-application)
7. [Docker Concepts Mastered](#-docker-concepts-mastered)
8. [Command Cheat Sheet](#-command-cheat-sheet)
9. [Repository Structure](#-repository-structure)
10. [Troubleshooting Lessons](#-troubleshooting-lessons)

---

## 🧭 About This Repository

This repository is my working record for the **DevOps** course. It holds the lab reports, the assignment submission, and the screenshots that prove each step was run on a real Ubuntu server, not just read about.

The thread running through everything:

> **Build it → Run it → Connect it → Persist it → Publish it → Verify it → Clean up.**

Every lab adds one layer on top of the previous one. By the end, a single `compose.yaml` file describes a full application (web front end, Flask APIs, Redis cache, MongoDB, a reverse proxy, WordPress with MariaDB), and the same image can be pushed to Docker Hub and a private Nexus registry.

---

## 🗺️ Learning Journey at a Glance

```mermaid
flowchart LR
    A[Lab 10<br/>Compose basics] --> B[Lab 10<br/>Flask + Redis]
    B --> C[Lab 10<br/>include, WordPress, Node.js]
    C --> D[Lab 11<br/>Build & push to Docker Hub]
    D --> E[Lab 11<br/>Compose pulls from registry]
    E --> F[Lab 11<br/>Push to Nexus private registry]
    F --> G[Assignment 01<br/>10-service app with Redis persistence]
```

| Stage | Where | What I proved | Key tools |
|------:|:------|:--------------|:----------|
| 1 | Lab 10 · Task 1 | Two containers share a network and reach each other by name | `compose.yaml`, `ubuntu`, `nginx` |
| 2 | Lab 10 · Task 2 | An image can be built from my own Dockerfile and published on a port | `Dockerfile`, `python:3.10-alpine` |
| 3 | Lab 10 · Task 3 | Code changes sync into a running container without a rebuild | `docker compose up --watch` |
| 4 | Lab 10 · Task 4 | Two services talk over the network and share state | Flask, Redis, `INCR` |
| 5 | Lab 10 · Task 5 | A large project can be split across files | `include:` |
| 6 | Lab 10 · Task 6 | Stateful apps keep their data in named volumes | WordPress, MariaDB, `down -v` |
| 7 | Lab 10 · Task 7 | A real Node.js app runs with MongoDB and a web admin UI | Node.js, MongoDB, Mongo Express |
| 8 | Lab 11 · Task 1 | Images are published to a public registry only after authentication | Docker Hub, Personal Access Token |
| 9 | Lab 11 · Task 2 | Compose runs the image that was pulled from the registry | `image:` instead of `build:` |
| 10 | Lab 11 · Task 3 | The same image lives in a private registry too | Nexus Repository, port 8007 |
| 11 | Lab 11 · Task 4 | Saved registry credentials are removed when the work is done | `docker logout`, `config.json` |
| 12 | Assignment 01 | Ten services, nine Flask apps plus Redis, with data that survives recreation | Compose, Redis volume, `git archive` |

---

## 🖥️ Lab Environment

| Item | Value |
|:-----|:------|
| Host OS | Ubuntu Server (VMware Workstation on Windows) |
| Hostname | `ubuntu` |
| Server user | `kiransiddique` |
| Server IP | `192.168.232.131` |
| Docker | Engine with the Compose plugin |
| Git hosting | GitHub (`KiranSiddique`), SSH key authentication |
| Container registries | Docker Hub (`kiransiddique`), Nexus Repository (port 8007) |

**Port map used across the labs**

| Port | Service | Lab |
|-----:|:--------|:----|
| 80 | WordPress | Lab 10 · T6 |
| 3000 | Node.js profile app | Lab 10 · T7, Lab 11 · T2 |
| 5000 | Assignment 01 main app | Assignment 01 |
| 8000 | Flask (Compose) | Lab 10 · T2–T5 |
| 8006 | Nexus web UI | Lab 11 · T3 |
| 8007 | Nexus Docker registry | Lab 11 · T3 |
| 8080 | Mongo Express | Lab 10 · T7, Lab 11 · T2 |
| 9000 | NGINX | Lab 10 · T1 |
| 27017 | MongoDB | Lab 10 · T7, Lab 11 · T2 |

---

## 🧪 Lab 10: Docker Compose

**Goal:** Describe multi-container applications in one declarative file and run them with a single command.

### Task 1: Start Ubuntu and NGINX with Compose

Two services on one default network. The NGINX container is reachable from Ubuntu by its service name, with no IP address needed, and from the browser on port 9000.

<p align="center">
<img src="Labs/Lab10/screenshots/task1_compose_yaml.png" width="48%" alt="Compose file for Ubuntu and NGINX">
<img src="Labs/Lab10/screenshots/task1_compose_ps.png" width="48%" alt="docker compose ps showing both containers">
</p>
<p align="center">
<img src="Labs/Lab10/screenshots/task1_nginx_curl.png" width="48%" alt="curl from ubuntu_container to nginx_container">
<img src="Labs/Lab10/screenshots/task1_nginx_ping.png" width="48%" alt="ping with 0% packet loss">
</p>
<p align="center">
<img src="Labs/Lab10/screenshots/task1_nginx_webpage.png" width="80%" alt="NGINX welcome page on port 9000">
</p>

> **Takeaway:** Compose creates a DNS entry for every service name. `nginx_container` resolves automatically inside the network.

### Task 2: Build and Run Flask with Compose

A custom Flask image is built from a Dockerfile (`python:3.10-alpine`), installs `requirements.txt`, and publishes container port 5000 on host port 8000.

<p align="center">
<img src="Labs/Lab10/screenshots/task2_compose_ps.png" width="48%" alt="Flask web service running on port 8000">
<img src="Labs/Lab10/screenshots/task2_flask_webpage.png" width="48%" alt="Flask inside Docker page">
</p>
<p align="center">
<img src="Labs/Lab10/screenshots/task2_compose_down.png" width="60%" alt="docker compose down removing containers and network">
</p>

> **Takeaway:** `build: .` plus `ports:` is the minimum needed to turn source code into a running, reachable service.

### Task 3: Update Flask Code with Compose Watch

`develop: watch` with `action: sync` pushes file edits into the running container. I changed the response text, saved the file, and the browser showed the new message without a rebuild.

<p align="center">
<img src="Labs/Lab10/screenshots/task3_compose_watch.png" width="48%" alt="Compose Watch syncing app.py and reloading Flask">
<img src="Labs/Lab10/screenshots/task3_flask_updated_page.png" width="48%" alt="Updated Flask message in the browser">
</p>

> **Takeaway:** Watch mode shortens the edit-test loop from minutes (rebuild) to about a second (sync).

### Task 4: Count Page Visits with Flask and Redis

A Flask app increments a counter stored in Redis using `INCR hits`. The hostname `redis` in the code resolves to the Redis service. The counter survives page refreshes because the state lives in Redis, not in the Flask process.

<p align="center">
<img src="Labs/Lab10/screenshots/task4_compose_ps.png" width="48%" alt="web and redis services running">
<img src="Labs/Lab10/screenshots/task4_counter_first_visit.png" width="48%" alt="First visit counter at 1">
</p>
<p align="center">
<img src="Labs/Lab10/screenshots/task4_counter_after_refresh.png" width="48%" alt="Counter after refreshing">
<img src="Labs/Lab10/screenshots/task4_compose_down.png" width="48%" alt="docker compose down removing web and redis">
</p>

> **Takeaway:** Stateless app containers plus a stateful cache is the basic pattern behind most real web systems.

### Task 5: Split Flask and Redis into Two Compose Files

The Redis service moved into `infra.yaml`, and `compose.yaml` pulls it in with `include:`. Both files are loaded as one project, and `depends_on` still works across them.

<p align="center">
<img src="Labs/Lab10/screenshots/task5_compose_files.png" width="48%" alt="Both YAML files and their contents">
<img src="Labs/Lab10/screenshots/task5_counter_page.png" width="48%" alt="Counter page with include setup">
</p>
<p align="center">
<img src="Labs/Lab10/screenshots/task5_compose_down.png" width="60%" alt="docker compose down for the include project">
</p>

> **Takeaway:** Splitting infrastructure from application code is how teams share the same database or cache definition across projects.

### Task 6: Run WordPress and MariaDB with Compose

WordPress talks to MariaDB by the hostname `db`. Two named volumes hold the database (`db_data`) and the site files (`wp_data`). I finished the installer in the browser, then removed everything with `down -v` once the dashboard screenshot was captured.

<p align="center">
<img src="Labs/Lab10/screenshots/task6_compose_ps.png" width="48%" alt="db and wordpress running">
<img src="Labs/Lab10/screenshots/task6_wordpress_dashboard.png" width="48%" alt="WordPress dashboard after installation">
</p>
<p align="center">
<img src="Labs/Lab10/screenshots/task6_compose_down_volumes.png" width="60%" alt="docker compose down -v removing containers and volumes">
</p>

> **Takeaway:** Named volumes outlive containers. `down` keeps them, `down -v` deletes them. Knowing which one to use protects data.

### Task 7: Run the Node.js App with MongoDB and Mongo Express

I cloned the `staging` branch of a Node.js profile app and ran it with its own `compose.yaml`: the app, MongoDB, and Mongo Express. I verified the web pages, read the logs (`docker compose logs --tail 5`), and removed the project with its volume.

<p align="center">
<img src="Labs/Lab10/screenshots/task7_compose_ps.png" width="80%" alt="my-app, mongo, and mongo-express running">
</p>
<p align="center">
<img src="Labs/Lab10/screenshots/task7_mongo_express_webpage.png" width="48%" alt="Mongo Express listing databases">
<img src="Labs/Lab10/screenshots/task7_profile_webpage.png" width="48%" alt="Node.js user profile page on port 3000">
</p>
<p align="center">
<img src="Labs/Lab10/screenshots/task7_compose_logs.png" width="48%" alt="Compose logs showing app listening on port 3000">
<img src="Labs/Lab10/screenshots/task7_compose_down_volumes.png" width="48%" alt="docker compose down -v for the Node.js project">
</p>

> **Takeaway:** A full stack is only trustworthy when you check each layer: containers up, pages loading, logs clean, and data handled correctly on teardown.

---

## 📦 Lab 11: Docker Hub and Nexus Registries

**Goal:** Move from images that exist only on one machine to images that can be pulled from anywhere, and make sure no credentials are left behind.

### Task 1: Build and Push to Docker Hub

- Built the Node.js image from the `staging` branch and tagged it as `docker.io/kiransiddique/my-app:1.0`.
- A push **without** login was rejected with `insufficient_scope: authorization failed`, which proved that publishing requires authentication.
- Logged in with a **Personal Access Token** (Read & Write) instead of the account password, so the token can be revoked at any time.
- Pushed tag `1.0`, confirmed it on Docker Hub, then deleted the local copy with `docker rmi`.

<p align="center">
<img src="Labs/Lab11/screenshots/task1_image_build.png" width="48%" alt="Image built and tagged">
<img src="Labs/Lab11/screenshots/task1_push_denied.png" width="48%" alt="Push denied without credentials">
</p>
<p align="center">
<img src="Labs/Lab11/screenshots/task1_docker_login.png" width="48%" alt="Docker login with token succeeded">
<img src="Labs/Lab11/screenshots/task1_image_push.png" width="48%" alt="Push of tag 1.0 succeeded">
</p>
<p align="center">
<img src="Labs/Lab11/screenshots/task1_dockerhub_tag.png" width="48%" alt="Tag 1.0 on Docker Hub">
<img src="Labs/Lab11/screenshots/task1_local_image_removed.png" width="48%" alt="Local image removed with docker rmi">
</p>

> **Takeaway:** A registry is the handoff point between "it works on my machine" and "it runs anywhere". Authentication decides who can publish.

### Task 2: Run the Published Image with Compose

I replaced `build: .` with `image: docker.io/kiransiddique/my-app:1.0` in `compose.yaml`. Because the local tag had been deleted, Compose had to pull the image from Docker Hub before starting the stack. I then checked Mongo Express (port 8080) and the profile page (port 3000).

<p align="center">
<img src="Labs/Lab11/screenshots/task2_registry_compose.png" width="48%" alt="compose.yaml using the Docker Hub image">
<img src="Labs/Lab11/screenshots/task2_compose_pull.png" width="48%" alt="Compose pulled the image and started the stack">
</p>
<p align="center">
<img src="Labs/Lab11/screenshots/task2_compose_ps.png" width="48%" alt="docker compose ps with the Docker Hub image">
<img src="Labs/Lab11/screenshots/task2_mongo_express_webpage.png" width="48%" alt="Mongo Express on port 8080">
</p>
<p align="center">
<img src="Labs/Lab11/screenshots/task2_profile_webpage.png" width="60%" alt="Node.js profile page from the registry image">
</p>

> **Takeaway:** Compose does not care where an image came from. Switching from `build:` to `image:` is how a team deploys the exact artifact that was tested.

### Task 3: Push the Same Image to Nexus

- Logged in to the private Nexus registry on `192.168.232.131:8007`.
- Tagged the image as `192.168.232.131:8007/my-app:1.0` and pushed it.
- The digest matched the Docker Hub push exactly: `sha256:68a8d617…b9298`. Both registries hold the identical image.
- Verified the tag in the Nexus web UI (port 8006) under `docker-hosted`.

<p align="center">
<img src="Labs/Lab11/screenshots/task3_nexus_login.png" width="48%" alt="Login to Nexus registry succeeded">
<img src="Labs/Lab11/screenshots/task3_nexus_push.png" width="48%" alt="Push to Nexus registry">
</p>
<p align="center">
<img src="Labs/Lab11/screenshots/task3_nexus_tag.png" width="80%" alt="Tag 1.0 in the Nexus docker-hosted repository">
</p>

> **Takeaway:** Identical digests prove the content is the same, no matter which registry serves it. Images are addressed by content, not by name.

### Task 4: Log Out and Clean Up Credentials

Docker stores registry logins in `~/.docker/config.json`, and by default they are base64-encoded, not encrypted. I logged out of both registries and confirmed the file was left with an empty `"auths": {}` section.

<p align="center">
<img src="Labs/Lab11/screenshots/task4_registry_logout.png" width="70%" alt="Logout from Docker Hub and Nexus">
</p>

> **Takeaway:** Leaving saved credentials on a shared server is a security risk. Logging out is part of the workflow, not an afterthought.

---

## 🏆 Assignment 01: Multi-Container Web Application

**Goal:** Start from a starter project with Redis-backed login, add five new Flask page containers, run ten services together, and prove that a saved account survives container recreation.

### Architecture

```mermaid
flowchart TB
    Browser([Browser<br/>192.168.232.131:5000])
    subgraph Compose network
        MAIN[main<br/>Flask · entry point]
        LOGIN[login · Flask]
        SIGNUP[signup · Flask]
        HOME[home · Flask]
        ABOUT[about · Flask]
        CONTACT[contact · Flask]
        PRIVACY[privacy · Flask]
        SETTINGS[settings · Flask]
        CREDITS[credits · Flask]
        REDIS[(redis:alpine<br/>redis-data → /data)]
    end
    Browser --> MAIN
    MAIN --> LOGIN & SIGNUP & HOME
    MAIN --> ABOUT & CONTACT & PRIVACY & SETTINGS & CREDITS
    LOGIN & SIGNUP --> REDIS
```

### Results

| Requirement | Result |
|:------------|:-------|
| Ten services in one Compose project | ✅ nine Flask services and Redis |
| Named volume at `/data` | ✅ `redis-data` mounted at `/data` |
| Five new pages through the entry point | ✅ About, Contact, Privacy, Settings, Credits |
| Data survives container recreation | ✅ `down` then `up -d`, same account signed in again |
| Source archive with Compose file, Dockerfiles, README | ✅ `git archive` listing verified |

### Evidence

<p align="center">
<img src="Assignments/Assignment01/screenshots/task1_clone_starter.png" width="48%" alt="Clone of the starter repository">
<img src="Assignments/Assignment01/screenshots/task1_starter_services.png" width="48%" alt="Starter files and initial service names">
</p>
<p align="center">
<img src="Assignments/Assignment01/screenshots/task2_five_running_containers.png" width="80%" alt="Five starter containers running">
</p>
<p align="center">
<img src="Assignments/Assignment01/screenshots/task3_flask_page_and_dockerfile.png" width="48%" alt="About Us route and Dockerfile">
<img src="Assignments/Assignment01/screenshots/task3_page_service_files.png" width="48%" alt="Five page folders with three files each">
</p>
<p align="center">
<img src="Assignments/Assignment01/screenshots/task4_compose_config.png" width="48%" alt="Compose validation and ten service names">
<img src="Assignments/Assignment01/screenshots/task4_ten_running_containers.png" width="48%" alt="Ten services running">
</p>
<p align="center">
<img src="Assignments/Assignment01/screenshots/task4_redis_volume.png" width="80%" alt="Redis PONG and volume mounted at /data">
</p>
<p align="center">
<img src="Assignments/Assignment01/screenshots/task5_signup.png" width="48%" alt="Sign Up page">
<img src="Assignments/Assignment01/screenshots/task5_profile_before.png" width="48%" alt="Profile before recreating containers">
</p>
<p align="center">
<img src="Assignments/Assignment01/screenshots/task5_about_page.png" width="48%" alt="About Us page">
<img src="Assignments/Assignment01/screenshots/task5_contact_page.png" width="48%" alt="Contact Us page">
</p>
<p align="center">
<img src="Assignments/Assignment01/screenshots/task5_privacy_page.png" width="48%" alt="Privacy Policy page">
<img src="Assignments/Assignment01/screenshots/task5_settings_page.png" width="48%" alt="Settings page">
</p>
<p align="center">
<img src="Assignments/Assignment01/screenshots/task5_credits_page.png" width="48%" alt="Credits page">
<img src="Assignments/Assignment01/screenshots/task5_recreate_containers.png" width="48%" alt="docker compose down and up -d output">
</p>
<p align="center">
<img src="Assignments/Assignment01/screenshots/task5_profile_after.png" width="80%" alt="Same account signed in after recreation">
</p>
<p align="center">
<img src="Assignments/Assignment01/screenshots/task6_source_archive.png" width="80%" alt="Source archive listing">
</p>

> **Takeaway:** Persistence is proven by behavior, not by assumption. The volume was never deleted, and the same account logged back in after the containers were rebuilt from scratch.

---

## 🧠 Docker Concepts Mastered

| Concept | What it means | Where I used it |
|:--------|:--------------|:----------------|
| **Image** | A read-only template built from a Dockerfile or pulled from a registry | Flask, Node.js, WordPress, Nginx |
| **Container** | A running instance of an image | Every service |
| **Dockerfile** | Recipe for building an image, layer by layer | Lab 10 T2, Assignment 01 |
| **Compose** | Declarative definition of a multi-container application | All of Lab 10 and Assignment 01 |
| **Service networking** | Service names become DNS names on the project network | NGINX, Redis, MongoDB, WordPress → DB |
| **Port publishing** | `host:container` mapping that exposes a service to the outside | 9000, 8000, 3000, 8080, 5000 |
| **Named volumes** | Storage managed by Docker that outlives containers | `db_data`, `wp_data`, `mongo-data`, `redis-data` |
| **Health checks** | Compose waits until a dependency reports healthy | Redis in Assignment 01 |
| **Compose Watch** | Syncs source edits into running containers | Lab 10 T3 |
| **`include:`** | Loads another Compose file into the same project | Lab 10 T5 |
| **Registries** | Storage and distribution for images, public (Docker Hub) or private (Nexus) | Lab 11 |
| **Digests** | Content hash that identifies an exact image | Verified identical across two registries |
| **Credential hygiene** | Personal access tokens, and `docker logout` at the end | Lab 11 T1 and T4 |

---

## ⌨️ Command Cheat Sheet

**Lifecycle**
```bash
docker compose up -d --build     # build images and start all services in background
docker compose ps                # list services, status and port mappings
docker compose logs --tail 5     # last lines from every service
docker compose down              # stop and remove containers and network (keeps volumes)
docker compose down -v           # the same, and also deletes named volumes (data loss!)
```

**Development loop**
```bash
docker compose up --watch        # sync file changes into running containers
docker compose config --services # list services defined in compose.yaml
docker compose config --quiet    # validate compose.yaml
```

**Inspect and debug**
```bash
docker compose exec <service> <command>    # run a command inside a running service
docker inspect --format '{{range .Mounts}}{{.Type}} {{.Name}} -> {{.Destination}}{{println}}{{end}}' "$(docker compose ps -q <service>)"
docker exec -it <container> /bin/bash       # open a shell in a container
```

**Images and registries**
```bash
docker build -t <user>/<image>:<tag> .                      # build and name an image
docker tag <src> <registry>/<image>:<tag>                   # add another name to an image
docker login <registry>                                     # authenticate
docker push <registry>/<image>:<tag>                        # publish
docker logout <registry>                                    # remove saved credentials
docker rmi <image>:<tag>                                    # delete a local tag
```

---

## 🗂️ Repository Structure

```
DevOps/
├── README.md                          ← you are here
├── Labs/
│   ├── Lab10/
│   │   ├── screenshots/               ← Lab 10 evidence
│   │   ├── Task1/  (Ubuntu + NGINX)
│   │   ├── Task2/  (Flask image)
│   │   ├── Task3/  (Compose Watch)
│   │   ├── Task4/  (Flask + Redis)
│   │   ├── Task5/  (include)
│   │   └── Task6/  (WordPress + MariaDB)
│   └── Lab11/
│       └── screenshots/               ← Lab 11 evidence
└── Assignments/
    └── Assignment01/
        ├── README.md                  ← assignment handout
        ├── Assignment01_Solution.pdf
        ├── Docker-multi-container.zip
        └── screenshots/               ← Assignment 01 evidence (18 files)
```

---

## 🔧 Troubleshooting Lessons

Real problems I hit and how I resolved them. These were some of the most useful lessons in the course.

| Problem | Cause | Fix |
|:--------|:------|:----|
| `ReadTimeoutError` while `pip install` ran during build | Slow download from PyPI on the VM network | `export PIP_DEFAULT_TIMEOUT=100`, then rebuild. The Dockerfile was fine. |
| Docker Hub push returned `insufficient_scope` | Not logged in to the CLI. Website sign-in does not sign in the CLI. | `docker login` with a Personal Access Token that has Read & Write |
| Nexus login returned `401 Unauthorized` despite correct credentials | Docker Bearer Token Realm was in *Available*, not *Active* | Moved it to *Active* in Security → Realms, saved, and retried |
| Nexus rejected the HTTP registry | Docker expects HTTPS by default | Added the endpoint to `insecure-registries` in `/etc/docker/daemon.json` (lab use only) |
| `Invalid credentials` after sign-up | Used a username that did not match the account that was created | Signed up with a known username and used the exact same one at login |
| Terminal prompt showed `^[[200~` garbage | Pasting into the terminal with bracketed paste mode | Paste one command at a time, or type the command, then clear the screen |

---

## 💡 Final Reflection

The biggest shift in this course was from thinking about **one** program to thinking about **a system**. A web app is no longer just code. It is a set of services with names, ports, dependencies, storage, and a lifecycle. Docker Compose makes that system something I can describe in a file, start with one command, check piece by piece, and tear down cleanly.

Registries added the second half of the story: once something is built, it has to be versioned, authenticated, stored, and handed off to someone else. The fact that the same digest appeared in Docker Hub and in Nexus was the moment that made the idea click for me.

---

<div align="center">

**Kiran Siddique · 2023-BCS-052 · DevOps (CS-649) · Fatima Jinnah Women University**

</div>
