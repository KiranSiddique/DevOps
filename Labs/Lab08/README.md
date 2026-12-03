<h1 align="center">Lab 08: Building, Networking &amp; Publishing Docker Applications</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Docker-29.1.3-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Ubuntu-26.04.1_LTS-E95420?logo=ubuntu&logoColor=white" alt="Ubuntu">
  <img src="https://img.shields.io/badge/MongoDB-latest-47A248?logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/NGINX-alpine-009639?logo=nginx&logoColor=white" alt="NGINX">
  <img src="https://img.shields.io/badge/Guided_Tasks-6%2F6-brightgreen" alt="Guided tasks">
  <img src="https://img.shields.io/badge/Bonus-not_attempted-lightgrey" alt="Bonus">
</p>

---

## 🎓 Student Card

| | |
|---|---|
| **Name** | Kiran Siddique |
| **Registration No.** | 2023-BCS-052 |
| **Section** | A |
| **GitHub** | [@KiranSiddique](https://github.com/KiranSiddique) |
| **Course** | DevOps (CS-649 Cloud DevOps) |
| **Instructor** | Sir Waqas Saleem |
| **Server** | Ubuntu 26.04.1 LTS · user `kiransiddique` · host `ubuntu` · `192.168.232.131` |
| **Submitted** | 4 December 2026 |

---

## 📊 Progress

| # | Task | Screenshots | Status |
|:-:|---|:-:|:-:|
| 1 | [Ubuntu image that prints a file](#task-1-build-an-ubuntu-image-that-prints-a-file) | 4 / 4 | ✅ |
| 2 | [HTML page served on port 3000](#task-2-serve-an-html-page-on-port-3000) | 4 / 4 | ✅ |
| 3 | [CMD vs ENTRYPOINT](#task-3-compare-cmd-and-entrypoint) | 6 / 6 | ✅ |
| 4 | [Containers on a Docker network](#task-4-connect-containers-with-a-docker-network) | 8 / 8 | ✅ |
| 5 | [MongoDB + mongo-express](#task-5-run-mongodb-and-mongo-express-on-a-docker-network) | 5 / 5 | ✅ |
| 6 | [Node.js app on host and in Docker](#task-6-run-the-nodejs-app-on-the-host-and-in-docker) | 6 / 6 | ✅ |
| ➕ | [Bonus: publish to AWS ECR](#bonus-publish-to-aws-ecr) | 0 / 6 | ⏭️ skipped |

**Total required screenshots:** 33 · `screenshots/` · ![progress](https://img.shields.io/badge/progress-33%2F33-success)

---

## 🗺️ Architecture

```mermaid
flowchart LR
  Browser(["🌐 Browser<br/>192.168.232.131"])

  subgraph HOST["Ubuntu host"]
    direction TB
    H3000[":3000"]
    H8081[":8081"]
    H27017[":27017"]
  end

  subgraph APPNET["app-net"]
    NGINX["nginx:alpine"]
    UBU["ubuntu-app-net"]
    UBU -- "curl http://nginx" --> NGINX
  end

  subgraph MONGONET["mongo-network"]
    MONGO[("mongodb")]
    MEXP["mongo-express"]
    APP["my-app:1.0"]
    MEXP -- "mongodb:27017" --> MONGO
    APP -- "mongodb:27017" --> MONGO
  end

  Browser --> H3000 --> APP
  Browser --> H8081 --> MEXP
  H27017 --> MONGO
```

---

## 🧭 Task Walkthrough

### Task 1: Build an Ubuntu Image that Prints a File
> Dockerfile builds `my-ubuntu:1.0`: `COPY` adds `myfile`, `RUN` appends a line, `ADD` downloads a logo, and `CMD` prints the file.

```bash
docker build --no-cache -t my-ubuntu:1.0 .
docker run --name my-ubuntu-demo my-ubuntu:1.0
docker logs my-ubuntu-demo
```

**Output:** `Hello from myfile` · `my text`

<details>
<summary>📸 Screenshots (4)</summary>

![task1_dockerfile](screenshots/task1_dockerfile.png)
![task1_image_build](screenshots/task1_image_build.png)
![task1_image_run](screenshots/task1_image_run.png)
![task1_container_logs](screenshots/task1_container_logs.png)

</details>

---

### Task 2: Serve an HTML Page on Port 3000
> `ENV PAGE_TITLE` feeds `RUN echo`, which writes `index.html` at build time. `python3 -m http.server` keeps the container alive.

```bash
docker build -t my-ubuntu:1.1 .
docker run -d --name my-ubuntu-web -p 3000:3000 my-ubuntu:1.1
docker ps
```

**Result:** tab title `DevOps` · heading `I am a DevOps engineer` → `http://192.168.232.131:3000`

<details>
<summary>📸 Screenshots (4)</summary>

![task2_web_files](screenshots/task2_web_files.png)
![task2_image_build](screenshots/task2_image_build.png)
![task2_container_running](screenshots/task2_container_running.png)
![task2_webpage](screenshots/task2_webpage.png)

</details>

---

### Task 3: Compare CMD and ENTRYPOINT
> `CMD` is **replaced** by arguments passed to `docker run`. `ENTRYPOINT` **receives** them as extra arguments.

| Image | Command | Output |
|---|---|---|
| `my-image:cmd` | `docker run my-image:cmd` | `Hello from CMD` |
| `my-image:cmd` | `docker run my-image:cmd ls -l` | directory listing (CMD replaced) |
| `my-image:entrypoint` | `docker run my-image:entrypoint` | `Hello from ENTRYPOINT` |
| `my-image:entrypoint` | `docker run my-image:entrypoint goodbye` | `Hello from ENTRYPOINT goodbye` |

<details>
<summary>📸 Screenshots (6)</summary>

![task3_cmd_dockerfile](screenshots/task3_cmd_dockerfile.png)
![task3_cmd_build](screenshots/task3_cmd_build.png)
![task3_cmd_run](screenshots/task3_cmd_run.png)
![task3_entrypoint_dockerfile](screenshots/task3_entrypoint_dockerfile.png)
![task3_entrypoint_build](screenshots/task3_entrypoint_build.png)
![task3_entrypoint_run](screenshots/task3_entrypoint_run.png)

</details>

---

### Task 4: Connect Containers with a Docker Network
> A user-defined network (`app-net`) lets containers reach each other **by name**. No host port mapping is needed.

```bash
docker network create app-net
docker run -d --name nginx --network app-net nginx:alpine
docker run --rm --network app-net alpine ping -c 3 nginx
docker run --rm --network app-net alpine wget -qO- http://nginx
docker run -it --network app-net --name ubuntu-app-net ubuntu /bin/bash
docker network inspect app-net
docker network disconnect app-net nginx && docker network connect app-net nginx
docker rm -f nginx ubuntu-app-net && docker network rm app-net
```

**Result:** Alpine and Ubuntu both reached `nginx` by name (`0% packet loss`, `Welcome to nginx!`). Cleanup removed everything.

<details>
<summary>📸 Screenshots (8)</summary>

![task4_network_setup](screenshots/task4_network_setup.png)
![task4_alpine_ping](screenshots/task4_alpine_ping.png)
![task4_alpine_http](screenshots/task4_alpine_http.png)
![task4_ubuntu_packages](screenshots/task4_ubuntu_packages.png)
![task4_ubuntu_http](screenshots/task4_ubuntu_http.png)
![task4_ubuntu_ping](screenshots/task4_ubuntu_ping.png)
![task4_network_inspect](screenshots/task4_network_inspect.png)
![task4_network_cleanup](screenshots/task4_network_cleanup.png)

</details>

---

### Task 5: Run MongoDB and mongo-express on a Docker Network
> Two containers share `mongo-network`. mongo-express finds the database by the name `mongodb`. Credentials come in through environment variables.

```bash
docker pull mongo
docker pull mongo-express
docker network create mongo-network
docker run -d -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=password \
  --name mongodb --network mongo-network mongo
docker run -d -p 8081:8081 -e ME_CONFIG_MONGODB_ADMINUSERNAME=admin \
  -e ME_CONFIG_MONGODB_ADMINPASSWORD=password -e ME_CONFIG_MONGODB_SERVER=mongodb \
  --network mongo-network --name mongo-express mongo-express
```

**Login:** `http://192.168.232.131:8081` with web credentials `admin` / `pass`.

<details>
<summary>📸 Screenshots (5)</summary>

![task5_mongo_pull](screenshots/task5_mongo_pull.png)
![task5_mongo_express_pull](screenshots/task5_mongo_express_pull.png)
![task5_images_network](screenshots/task5_images_network.png)
![task5_containers_run](screenshots/task5_containers_run.png)
![task5_mongo_express_webpage](screenshots/task5_mongo_express_webpage.png)

</details>

---

### Task 6: Run the Node.js App on the Host and in Docker
> First the app runs on the host, connecting to `localhost:27017` (published port). Then it runs in Docker, connecting to `mongodb:27017` on `mongo-network`.

```bash
# Host run
cd ~/nodejs-app/app
sed -i 's/@mongodb:27017/@localhost:27017/' server.js
npm install && node server.js

# Container run
sed -i 's/@localhost:27017/@mongodb:27017/' server.js
cd ~/nodejs-app
docker build -t my-app:1.0 .
docker run -d -p 3000:3000 --network mongo-network --name my-app my-app:1.0
```

**Result:** User profile app is served on `http://192.168.232.131:3000` both from the host and from the container.

<details>
<summary>📸 Screenshots (6)</summary>

![task6_server_js](screenshots/task6_server_js.png)
![task6_app_running](screenshots/task6_app_running.png)
![task6_webpage](screenshots/task6_webpage.png)
![task6_container_server_js](screenshots/task6_container_server_js.png)
![task6_image_build](screenshots/task6_image_build.png)
![task6_container_webpage](screenshots/task6_container_webpage.png)

</details>

---

## 🛠️ Troubleshooting Log

Problems met during the lab and how they were solved.

| Problem | Cause | Fix |
|---|---|---|
| `git clone` stopped with `RPC failed` | Unstable VM network | Sparse clone (`--filter=blob:none --sparse`) and HTTP/1.1 |
| `docker build` failed at `ADD` (`TLS handshake timeout`) | Slow network to python.org | Rebuilt with `--no-cache` |
| Port 3000 already allocated | `intellij-idea-docker-intellij-1` used port 3000 | `docker stop` that container, then start the web container |
| Container name conflict | Failed earlier run left a container with the same name | `docker rm my-ubuntu-web` |
| `getaddrinfo EAI_AGAIN mongodb` on host | `mongodb` resolves only inside `mongo-network` | Use `localhost:27017` for the host run |
| `ERR_CONNECTION_REFUSED` on port 8081 | mongo-express was still waiting for MongoDB | Waited for the server to start, then reloaded |
| `npm install` timeout while building the image | npm registry response timeout | Rebuilt; the second build succeeded |
| Terminal flooded with `^[[2~` | Bracketed-paste junk from pasting into the terminal | Typed commands manually, reset with `reset` |

---

## ✅ Submission Checklist

- [x] Task 1: Dockerfile and `myfile`
- [x] Task 2: Dockerfile with `ENV PAGE_TITLE` and `RUN echo`
- [x] Task 3: `cmd/Dockerfile` and `entrypoint/Dockerfile`
- [x] Task 4: network setup, ping, HTTP, inspect and cleanup
- [x] Task 5: images, network, container runs, mongo-express login
- [x] Task 6: `server.js` change, host run, `my-app:1.0` image and container
- [x] 33 required screenshots in `screenshots/`
- [ ] Bonus task (AWS ECR), not attempted

---

## 📁 Repository Layout

```
Labs/Lab08/
├── README.md
├── task1/          Dockerfile, myfile
├── task2/          Dockerfile
├── task3/
│   ├── cmd/        Dockerfile
│   └── entrypoint/ Dockerfile
└── screenshots/    33 required PNG files
```

---

<p align="center"><sub>Built with Docker · Tested on Ubuntu 26.04.1 LTS · Fatima Jinnah Women University, Department of Computer Sciences</sub></p>
