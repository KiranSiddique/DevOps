<div align="center">

# 🐳 Lab 11: Publish and Run Docker Images with Docker Hub

**Fatima Jinnah Women University · Department of Computer Sciences**
DevOps (CS-649 Cloud DevOps) · Instructor: Sir Waqas Saleem

![Docker](https://img.shields.io/badge/Docker-Hub-2496ED?logo=docker&logoColor=white)
![Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Nexus](https://img.shields.io/badge/Sonatype-Nexus-1B1C30?logo=sonatype&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

</div>

| | |
|---|---|
| **Student** | Kiran Siddique |
| **Registration No.** | 2023-BCS-052 |
| **Section** | A |
| **GitHub username** | KiranSiddique |
| **Docker Hub username** | kiransiddique |
| **Execution environment** | Assigned Ubuntu server (`kiransiddique@ubuntu`, `192.168.232.131`) |
| **Submission** | `DevOps/Labs/Lab11` |

---

## 📌 What this lab is about

I build the Node.js image from the **staging** branch and publish it to **Docker Hub**. Then I run the app, MongoDB and Mongo Express with **Docker Compose** using the published image (no local build), push the same image to my own **Nexus** Docker registry, and finally log out of both registries and check that the saved logins are gone.

```mermaid
flowchart LR
    A[Task 1<br/>docker build] --> B[Docker Hub<br/>push tag 1.0]
    B --> C[Task 2<br/>Compose pulls and runs]
    C --> D[Task 3<br/>tag + push to Nexus :8007]
    D --> E[Task 4<br/>docker logout x2]
```

## 🎯 Objectives

- Build and tag an image for a repository in my own Docker Hub namespace.
- Use a **personal access token** to sign in to the Docker CLI and push the image.
- Update Compose to pull the published image, then verify the whole stack in the terminal and the browser.
- Tag and push the same image to a Nexus **docker (hosted)** repository.
- Log out of both registries and verify that their saved logins are removed.

## ✅ Prerequisites

- Git, Docker and Docker Compose on the Ubuntu server.
- A Docker Hub account with a verified email.
- Ports **3000**, **8080** and **27017** free (finish the Lab 10 cleanup first if that stack still runs).
- The Lab 06 Nexus instance with ports **8006** (web UI) and **8007** (Docker registry). If it was deleted, Task 3 shows how to recreate it.

## 🧩 Set the variables once

Every command below uses these two variables, so you only change your details here and can copy-paste the rest as it is.

```bash
export DOCKERHUB_USERNAME=kiransiddique
export NEXUS_HOST=192.168.232.131
```

> The variables live only in the current terminal. If you open a new terminal, run these two lines again.

## 🗂️ Repository structure

```text
DevOps/
└── Labs/
    ├── Lab01/ … Lab10/
    └── Lab11/
        ├── README.md                 ← this file
        ├── Lab11_Solution.pdf        ← report with identity, captions and evidence
        └── screenshots/
            ├── task1_image_build.png
            ├── task1_push_denied.png
            ├── task1_docker_login.png
            ├── task1_image_push.png
            ├── task1_dockerhub_tag.png
            ├── task1_local_image_removed.png
            ├── task2_registry_compose.png
            ├── task2_compose_pull.png
            ├── task2_compose_ps.png
            ├── task2_mongo_express_webpage.png
            ├── task2_profile_webpage.png
            ├── task3_nexus_login.png
            ├── task3_nexus_push.png
            ├── task3_nexus_tag.png
            └── task4_registry_logout.png
```

Prepare the screenshot folder:

```bash
mkdir -p ~/DevOps/Labs/Lab11/screenshots
```

## 📋 Task list

| Task | Topic | Screenshots |
|---|---|:---:|
| [Task 1](#task-1--build-and-push-an-image-to-docker-hub) | Build and push an image to Docker Hub | 6 |
| [Task 2](#task-2--run-the-docker-hub-image-with-compose) | Run the Docker Hub image with Compose | 5 |
| [Task 3](#task-3--push-an-image-to-the-nexus-registry) | Push an image to the Nexus registry | 3 |
| [Task 4](#task-4--log-out-of-docker-hub-and-nexus) | Log out of Docker Hub and Nexus | 1 |

## 🔖 How an image reference is built

| Reference | Registry | Namespace | Repository : Tag |
|---|---|---|---|
| `docker.io/$DOCKERHUB_USERNAME/my-app:1.0` | Docker Hub | your Docker Hub username | `my-app : 1.0` |
| `$NEXUS_HOST:8007/my-app:1.0` | Nexus (server IP + port 8007) | none (hosted repo `docker-hosted`) | `my-app : 1.0` |

---

## Task 1 · Build and push an image to Docker Hub

### 1.1 Clone and build

Clone the staging branch (if `~/nodejs-app-staging` already exists from Lab 10, reuse it and make sure it is up to date), then build the image with your Docker Hub name.

```bash
git clone --branch staging --single-branch \
  https://github.com/WaqasSaleem97/nodejs-app.git ~/nodejs-app-staging
cd ~/nodejs-app-staging
docker build -t $DOCKERHUB_USERNAME/my-app:1.0 .
```

![Image build](screenshots/task1_image_build.png)
*`task1_image_build.png` – successful build and the tag for my Docker Hub namespace.*

### 1.2 Create the repository on Docker Hub

On Docker Hub open **My Hub → Repositories → Create repository**, choose your own namespace, name it `my-app`, set it to **Public** and select **Create**.

### 1.3 Try to push while signed out

Sign out of the CLI first (the website login does not count), then push. The push must fail.

```bash
docker logout
docker push $DOCKERHUB_USERNAME/my-app:1.0
```

![Push denied](screenshots/task1_push_denied.png)
*`task1_push_denied.png` – `insufficient_scope: authorization failed` because the CLI has no credentials.*

### 1.4 Create a personal access token and log in

In Docker Home go to **Account settings → Personal access tokens → Generate new token**. Add a description, set an expiry that covers the lab, choose **Read & Write**, then copy the token. Paste it at the password prompt (keep it out of screenshots and out of the repo).

```bash
docker login -u $DOCKERHUB_USERNAME
```

![Docker login](screenshots/task1_docker_login.png)
*`task1_docker_login.png` – `Login Succeeded`, token not visible.*

### 1.5 Push again

```bash
docker push $DOCKERHUB_USERNAME/my-app:1.0
```

![Image push](screenshots/task1_image_push.png)
*`task1_image_push.png` – push of tag `1.0` succeeded.*

### 1.6 Check the tag on Docker Hub

Open your `my-app` repository and look at the **Tags** tab for `1.0`.

![Docker Hub tag](screenshots/task1_dockerhub_tag.png)
*`task1_dockerhub_tag.png` – tag `1.0` on Docker Hub.*

### 1.7 Remove the local copy

```bash
docker rmi $DOCKERHUB_USERNAME/my-app:1.0
```

![Local image removed](screenshots/task1_local_image_removed.png)
*`task1_local_image_removed.png` – the local tag is gone, the tag stays on Docker Hub for Task 2.*

---

## Task 2 · Run the Docker Hub image with Compose

### 2.1 Point `my-app` to the published image

In `~/nodejs-app-staging/compose.yaml` remove `build: .` from the `my-app` service and use the Docker Hub reference. Keep the rest of the file (MongoDB, Mongo Express and the volume) unchanged.

```yaml
services:
  my-app:
    image: docker.io/kiransiddique/my-app:1.0
```

Quick way from the terminal (removes `build: .` and fixes the image line), then check the file:

```bash
cd ~/nodejs-app-staging
sed -i '/^\s*build: \.\s*$/d' compose.yaml
sed -i "s|image: my-app:1.0|image: docker.io/$DOCKERHUB_USERNAME/my-app:1.0|" compose.yaml
cat compose.yaml
```

![Compose file](screenshots/task2_registry_compose.png)
*`task2_registry_compose.png` – `my-app` uses the Docker Hub image and has no `build: .`.*

### 2.2 Start the stack

```bash
docker compose up -d
```

Compose pulls the app image from Docker Hub, because the local tag was removed in Task 1.

![Compose pull](screenshots/task2_compose_pull.png)
*`task2_compose_pull.png` – image pulled from Docker Hub and the stack started.*

### 2.3 Check the services

```bash
docker compose ps
```

![Compose ps](screenshots/task2_compose_ps.png)
*`task2_compose_ps.png` – `my-app`, `mongo` and `mongo-express` running with ports 3000 and 8080.*

### 2.4 Mongo Express (port 8080)

Open `http://$NEXUS_HOST:8080` (the same server IP) and sign in with the Mongo Express credentials from the lab (`admin` / `pass`).

![Mongo Express](screenshots/task2_mongo_express_webpage.png)
*`task2_mongo_express_webpage.png` – Mongo Express on port 8080.*

### 2.5 Node.js profile page (port 3000)

Open `http://$NEXUS_HOST:3000`.

![Profile page](screenshots/task2_profile_webpage.png)
*`task2_profile_webpage.png` – the Node.js User profile page on port 3000.*

---

## Task 3 · Push an image to the Nexus registry

Port **8006** is the Nexus web interface and port **8007** is used for Docker commands.

### 3.1 Make sure Nexus is running

```bash
docker ps -a | grep nexus      # running? reuse it
docker start nexus             # exists but stopped
```

If the container was deleted, recreate it:

```bash
docker run -d \
  --name nexus \
  --restart unless-stopped \
  -p 8006:8081 \
  -p 8007:8007 \
  -v nexus-data:/nexus-data \
  sonatype/nexus3:latest
```

Wait until `http://$NEXUS_HOST:8006` opens. On a fresh instance finish the setup from Lab 06, Task 1.

### 3.2 Check the `docker-hosted` repository

If `docker-hosted` does not exist, create it as in Lab 06, Task 6. It must be **online** and its **HTTP connector** must be **8007**. Under **Security → Realms** the **Docker Bearer Token Realm** must be in the *Active* list (move it from *Available* and press **Save**).

> 💡 If `docker login` answers `401 Unauthorized` with the correct password, this realm is almost always the reason.

### 3.3 Allow the HTTP registry in Docker

```bash
sudo mkdir -p /etc/docker
sudo nano /etc/docker/daemon.json
```

```json
{
  "insecure-registries": [
    "192.168.232.131:8007"
  ]
}
```

If the file already has settings, keep them and only add the endpoint to the list. Then reload Docker:

```bash
sudo systemctl reload docker
```

### 3.4 Log in to Nexus

```bash
docker login $NEXUS_HOST:8007
```

![Nexus login](screenshots/task3_nexus_login.png)
*`task3_nexus_login.png` – `Login Succeeded` for the Nexus address, no credentials visible.*

### 3.5 Tag and push

```bash
docker tag $DOCKERHUB_USERNAME/my-app:1.0 \
  $NEXUS_HOST:8007/my-app:1.0
docker push $NEXUS_HOST:8007/my-app:1.0
```

![Nexus push](screenshots/task3_nexus_push.png)
*`task3_nexus_push.png` – the image pushed to `docker-hosted`.*

### 3.6 Check the tag in Nexus

Open `http://$NEXUS_HOST:8006`, then **Browse → docker-hosted → v2 → my-app → tags** and check that `1.0` is listed.

![Nexus tag](screenshots/task3_nexus_tag.png)
*`task3_nexus_tag.png` – tag `1.0` in Nexus on port 8006.*

---

## Task 4 · Log out of Docker Hub and Nexus

Check the saved logins first (privately, do **not** screenshot or submit this file, it can contain encoded credentials), then clear the screen:

```bash
cat ~/.docker/config.json
clear
```

Log out of both registries:

```bash
docker logout
docker logout $NEXUS_HOST:8007
```

![Registry logout](screenshots/task4_registry_logout.png)
*`task4_registry_logout.png` – both logout commands and their output, config file not shown.*

Check again that both entries are gone (`auths` may be empty):

```bash
cat ~/.docker/config.json
```

---

## 🧯 Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `push access denied … insufficient_scope` | Not logged in, or repository missing | Create the repo, then `docker login -u $DOCKERHUB_USERNAME` with the token |
| `401 Unauthorized` on Nexus login | Docker Bearer Token Realm not active, or wrong user | Activate the realm, use a user that can push to `docker-hosted` |
| `server gave HTTP response to HTTPS client` | `insecure-registries` missing | Add `NEXUS_HOST:8007` to `daemon.json` and reload Docker |
| Port 3000/8080/27017 already in use | Old stack still running | `docker compose down` in the old project folder |
| `.pdf` ignored by Git | Repository ignore rules | `git add -f Labs/Lab11/Lab11_Solution.pdf` |

## 🔐 Screenshot rules (short version)

- Terminal prompt must show `YourGitHubUsername@ubuntu`.
- For browser evidence show the page, the address bar and the Ubuntu terminal beside it.
- Exact filenames, saved in `Labs/Lab11/screenshots/`, unedited and readable.
- No passwords, tokens or private keys in any screenshot.
- Own work only.

## ✔️ Final checklist

- [x] Built `$DOCKERHUB_USERNAME/my-app:1.0` from the staging branch
- [x] Captured the push denial, signed in with a token and pushed tag `1.0`
- [x] Verified the tag on Docker Hub and removed the local tag
- [x] Compose uses the Docker Hub image for `my-app` (no `build: .`)
- [x] Compose pulled the image; Mongo Express (8080) and the profile app (3000) open
- [x] Pushed `my-app:1.0` to `docker-hosted` and verified the tag in Nexus
- [x] Logged out of Docker Hub and Nexus and checked that both logins were removed
- [x] All 15 screenshots use the exact filenames
- [x] `Lab11_Solution.pdf` contains my identity, captions and the evidence in task order
- [x] `Labs/Lab11` is visible on GitHub

## 📤 Submission

```bash
cd ~/DevOps
git add -f Labs/Lab11
git commit -m "Add Lab 11 submission"
git push
```

Submit the URL of your own directory: `https://github.com/<your-github-username>/DevOps/tree/main/Labs/Lab11`

## 📚 References

- [Docker Hub: Create a repository](https://docs.docker.com/docker-hub/repos/create/)
- [Docker Hub: Personal access tokens](https://docs.docker.com/security/access-tokens/)
- [docker login](https://docs.docker.com/reference/cli/docker/login/) · [docker logout](https://docs.docker.com/reference/cli/docker/logout/)
- [docker image tag](https://docs.docker.com/reference/cli/docker/image/tag/)
- [Docker Compose up](https://docs.docker.com/reference/cli/docker/compose/up/)
- [Insecure registries](https://docs.docker.com/reference/cli/dockerd/#insecure-registries)
- [Sonatype Nexus: Docker authentication](https://help.sonatype.com/en/docker-authentication.html)
