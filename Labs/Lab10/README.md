# Lab 10: Build and Manage Multi-Container Applications with Docker Compose

**Course:** DevOps (CS-649 Cloud DevOps) · **Instructor:** Sir Waqas Saleem · **Section:** A
**Student:** Kiran Siddique · **Registration No.:** 2023-BCS-052 · **GitHub:** KiranSiddique
**Repository path:** `DevOps/Labs/Lab10/`

---

## Table of Contents

1. [Overview](#overview)
2. [Environment](#environment)
3. [Concepts](#concepts)
4. [Task Walkthrough](#task-walkthrough)
   - [Task 1: NGINX and Ubuntu with Compose](#task-1-nginx-and-ubuntu-with-compose)
   - [Task 2: Flask with Compose](#task-2-flask-with-compose)
   - [Task 3: Compose Watch](#task-3-compose-watch)
   - [Task 4: Flask and Redis visit counter](#task-4-flask-and-redis-visit-counter)
   - [Task 5: include with two Compose files](#task-5-include-with-two-compose-files)
   - [Task 6: WordPress and MariaDB](#task-6-wordpress-and-mariadb)
   - [Task 7: Node.js app with MongoDB and Mongo Express](#task-7-nodejs-app-with-mongodb-and-mongo-express)
5. [Screenshots](#screenshots)
6. [Folder Structure](#folder-structure)
7. [Cleanup and Ports](#cleanup-and-ports)

---

## Overview

This lab uses Docker Compose to define, run, and manage multi-container applications from a single file. Each task adds one idea:

| Task | Topic | Key Compose feature |
|---|---|---|
| 1 | Ubuntu and NGINX on one network | `services`, `container_name`, `ports`, `tty`, `command` |
| 2 | Build and run a Flask image | `build`, `ports` |
| 3 | Sync code changes into a running container | `develop: watch` (`docker compose up --watch`) |
| 4 | Count page visits with Redis | `depends_on`, service name as hostname |
| 5 | Split configuration across files | `include` |
| 6 | WordPress backed by MariaDB | named volumes, `restart`, `down -v` |
| 7 | Node.js profile app with MongoDB and Mongo Express | Git branch clone, `up --build`, `logs` |

---

## Environment

| Item | Value |
|---|---|
| Server | Ubuntu server (accessed over SSH from Windows) |
| User | `kiransiddique` |
| Hostname | `ubuntu` |
| IP address | `192.168.232.131` |
| Working directory | `~/DevOps/Labs/Lab10/TaskN` |
| Ports used | 9000 (NGINX), 8000 (Flask), 80 (WordPress), 8080 (Mongo Express), 3000 (Node.js app), 27017 (MongoDB) |

---

## Concepts

- **Services.** Each entry under `services:` is one container. Compose gives every service a hostname equal to its name, so `nginx`, `redis`, `db`, and `mongodb` are reachable from other containers on the same project network.
- **Container names and published ports.** `container_name` fixes the name. `ports: "9000:80"` maps host port 9000 to container port 80.
- **Build.** `build: .` tells Compose to build the image from the Dockerfile in the same folder.
- **Watch.** `develop: watch` with `action: sync` copies changed files into the running container, so the Flask debug reloader picks up the change without a rebuild.
- **Dependencies.** `depends_on` starts Redis (or the database) before the web service.
- **include.** The `include:` key loads another Compose file into the same project, so one file can hold shared infrastructure.
- **Volumes.** Named volumes such as `db_data` and `wp_data` keep data after containers stop. `docker compose down -v` removes them.

---

## Task Walkthrough

### Task 1: NGINX and Ubuntu with Compose

**Goal:** Start an Ubuntu container and an NGINX container together, reach NGINX by its container name from Ubuntu, and open NGINX in the browser on port 9000.

**Compose file (`Task1/compose.yaml`):**
```yaml
services:
  ubuntu:
    image: ubuntu:latest
    container_name: ubuntu_container
    tty: true
    command: ["sleep", "infinity"]

  nginx:
    image: nginx:latest
    container_name: nginx_container
    ports:
      - "9000:80"
```

**Steps:**
```bash
cd ~/DevOps/Labs/Lab10/Task1
docker compose up                       # terminal 1, keep open
docker compose ps                       # terminal 2
docker exec -it ubuntu_container /bin/bash
apt update && apt install -y iputils-ping curl
curl http://nginx_container             # shows the NGINX HTML page
ping nginx_container                    # Ctrl+C after a few replies
# Ctrl+P, Ctrl+Q to detach
```
Browser: `http://192.168.232.131:9000` shows the NGINX welcome page.

**What it proves:** `ubuntu_container` reaches `nginx_container` by name on the Compose network. The browser reaches the same service through the published port.

**Cleanup:** `Ctrl+C` in terminal 1, then `docker compose down`.

**Screenshots:** `task1_compose_yaml.png`, `task1_compose_ps.png`, `task1_nginx_curl.png`, `task1_nginx_ping.png`, `task1_nginx_webpage.png`

---

### Task 2: Flask with Compose

**Goal:** Build a Flask image from a Dockerfile and publish it on port 8000.

**Files:** `Task2/app.py`, `Task2/requirements.txt`, `Task2/Dockerfile`, `Task2/compose.yaml`

`app.py` returns `Flask inside Docker!!` on `/`. The Dockerfile uses `python:3.10-alpine`, installs Flask, and runs `flask run --debug`.

```dockerfile
FROM python:3.10-alpine
WORKDIR /code
ENV FLASK_APP=app.py
ENV FLASK_RUN_HOST=0.0.0.0
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["flask", "run", "--debug"]
```

```yaml
services:
  web:
    build: .
    ports:
      - "8000:5000"
```

**Steps:**
```bash
cd ~/DevOps/Labs/Lab10/Task2
docker compose up -d
docker compose ps
```
Browser: `http://192.168.232.131:8000` shows `Flask inside Docker!!`.
```bash
docker compose down
```

**What it proves:** Compose builds the image, starts the container, and maps host port 8000 to container port 5000.

**Screenshots:** `task2_compose_ps.png`, `task2_flask_webpage.png`, `task2_compose_down.png`

---

### Task 3: Compose Watch

**Goal:** Edit `app.py` and see the change in the running container without rebuilding.

**Setup:** Copy the Task 2 files into `Task3/`, then change `compose.yaml` to add the watch rule:

```yaml
services:
  web:
    build: .
    ports:
      - "8000:5000"
    develop:
      watch:
        - action: sync
          path: .
          target: /code
```

**Steps:**
```bash
cd ~/DevOps/Labs/Lab10/Task3
docker compose up --watch
```
Change the return text in `app.py` to `Flask updated with Compose Watch!` and save. Watch prints `Syncing service "web" after 1 changes were detected`, and Flask reloads from `/code/app.py`. Refresh `http://192.168.232.131:8000`.
```bash
docker compose down
```

**What it proves:** Watch syncs the edited file into `/code` and the Flask debug reloader serves the new text.

**Screenshots:** `task3_compose_watch.png`, `task3_flask_updated_page.png`

---

### Task 4: Flask and Redis visit counter

**Goal:** Connect Flask to Redis and increment a counter on every request.

**Files:** `Task4/app.py`, `Task4/requirements.txt` (`flask` and `redis` on separate lines), `Task4/Dockerfile`, `Task4/compose.yaml`

```python
from flask import Flask
import redis

app = Flask(__name__)
cache = redis.Redis(host='redis', port=6379)

@app.route('/')
def hello():
    count = cache.incr('hits')
    return f'Hello! You have visited this page {count} times.\n'
```

```yaml
services:
  web:
    build: .
    ports:
      - "8000:5000"
    depends_on:
      - redis

  redis:
    image: redis:alpine
```

The hostname `redis` in `app.py` works because Compose names the service `redis` on the project network. `INCR` creates the key `hits` at 1 and increases it on each request.

**Steps:**
```bash
cd ~/DevOps/Labs/Lab10/Task4
docker compose up -d
docker compose ps
```
Browser: `http://192.168.232.131:8000` shows `visited this page 1 times`. Refresh two or three times and the number rises.
```bash
docker compose down
```

**Screenshots:** `task4_compose_ps.png`, `task4_counter_first_visit.png`, `task4_counter_after_refresh.png`, `task4_compose_down.png`

---

### Task 5: include with two Compose files

**Goal:** Move Redis into its own file and load it with `include`.

**Files:**
- `Task5/infra.yaml` defines `redis` only.
- `Task5/compose.yaml` includes `infra.yaml` and defines `web`.

```yaml
# infra.yaml
services:
  redis:
    image: redis:alpine
```

```yaml
# compose.yaml
include:
  - infra.yaml

services:
  web:
    build: .
    ports:
      - "8000:5000"
    depends_on:
      - redis
```

**Steps:**
```bash
cd ~/DevOps/Labs/Lab10/Task5
ls
cat infra.yaml
cat compose.yaml
docker compose up -d
```
Browser: `http://192.168.232.131:8000` and refresh to see the counter increase.
```bash
docker compose down
```

**What it proves:** One project runs both services. `web` depends on `redis`, even though Redis is defined in another file.

**Screenshots:** `task5_compose_files.png`, `task5_counter_page.png`, `task5_compose_down.png`

---

### Task 6: WordPress and MariaDB

**Goal:** Run WordPress with a MariaDB database, each with its own named volume.

**Compose file (`Task6/compose.yaml`):**
```yaml
services:
  db:
    image: mariadb:10.6.4-focal
    command: --default-authentication-plugin=mysql_native_password
    restart: always
    volumes:
      - db_data:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: somewordpress
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
    expose:
      - "3306"
      - "33060"

  wordpress:
    image: wordpress:latest
    restart: always
    ports:
      - "80:80"
    volumes:
      - wp_data:/var/www/html
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress

volumes:
  db_data:
  wp_data:
```

**Steps:**
```bash
cd ~/DevOps/Labs/Lab10/Task6
docker compose up -d
docker compose ps
```
Browser: `http://192.168.232.131/`. Choose a language, complete the installer with my own admin username and password, then log in to the dashboard. The password is not shown in the screenshot.
```bash
docker compose down -v
```

**What it proves:** WordPress reaches MariaDB at the hostname `db`. `down -v` removes the containers and both named volumes, so the site and database are deleted with the project.

**Screenshots:** `task6_compose_ps.png`, `task6_wordpress_dashboard.png`, `task6_compose_down_volumes.png`

---

### Task 7: Node.js app with MongoDB and Mongo Express

> **Status:** Task 7 screenshots are pending and not yet included in this submission.

**Goal:** Clone the `staging` branch of the Node.js profile app, then run the app, MongoDB, and Mongo Express together from its Compose file.

**Steps:**
```bash
git clone --branch staging --single-branch https://github.com/WaqasSaleem97/nodejs-app.git ~/nodejs-app-staging
cd ~/nodejs-app-staging
docker compose up -d --build
docker compose ps
```

Browser checks:
- Mongo Express: `http://192.168.232.131:8080`, login `admin` / `pass`.
- Profile app: `http://192.168.232.131:3000`.

Logs and cleanup:
```bash
docker compose logs
docker compose down -v
```

`down -v` also removes the project's `mongo-data` volume.

**Screenshots:** `task7_mongo_express_webpage.png`, `task7_profile_webpage.png`, `task7_compose_ps.png`, `task7_compose_logs.png`, `task7_compose_down_volumes.png`

---

## Screenshots

Screenshots are taken from the Ubuntu terminal and the Windows browser.

| Rule | How it was done |
|---|---|
| Terminal evidence | The `kiransiddique@ubuntu:~/...$` prompt is visible with the command and its output. |
| Browser evidence | The browser address bar shows the URL with its port, and the Ubuntu terminal prompt is visible beside the page. |
| Passwords | The WordPress admin password and any secrets are kept out of frame. |
| Names | Files use the exact lowercase names from the lab, saved in `Labs/Lab10/screenshots/`. |

---

## Folder Structure

```
Labs/Lab10/
├── README.md
├── Lab10_Solution.pdf
├── Task1/
│   └── compose.yaml
├── Task2/
│   ├── app.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── compose.yaml
├── Task3/
│   ├── app.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── compose.yaml
├── Task4/
│   ├── app.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── compose.yaml
├── Task5/
│   ├── app.py
│   ├── requirements.txt
│   ├── Dockerfile
│   ├── infra.yaml
│   └── compose.yaml
├── Task6/
│   └── compose.yaml
└── screenshots/
    ├── task1_compose_yaml.png
    ├── task1_compose_ps.png
    ├── task1_nginx_curl.png
    ├── task1_nginx_ping.png
    ├── task1_nginx_webpage.png
    ├── task2_compose_ps.png
    ├── task2_flask_webpage.png
    ├── task2_compose_down.png
    ├── task3_compose_watch.png
    ├── task3_flask_updated_page.png
    ├── task4_compose_ps.png
    ├── task4_counter_first_visit.png
    ├── task4_counter_after_refresh.png
    ├── task4_compose_down.png
    ├── task5_compose_files.png
    ├── task5_counter_page.png
    ├── task5_compose_down.png
    ├── task6_compose_ps.png
    ├── task6_wordpress_dashboard.png
    ├── task6_compose_down_volumes.png
    ├── task7_mongo_express_webpage.png
    ├── task7_profile_webpage.png
    ├── task7_compose_ps.png
    ├── task7_compose_logs.png
    └── task7_compose_down_volumes.png
```

---

## Cleanup and Ports

Each task ends with `docker compose down`. Task 6 and Task 7 use `down -v`, which also removes volumes.

| Port | Used by | Task |
|---|---|---|
| 9000 | NGINX | 1 |
| 8000 | Flask web (Tasks 2 to 5) | 2 to 5 |
| 80 | WordPress | 6 |
| 8080 | Mongo Express | 7 |
| 3000 | Node.js profile app | 7 |
| 27017 | MongoDB | 7 |

Only one task should hold port 8000 at a time, so run `docker compose down` before starting the next Flask task.

---

<div align="center">

**Lab 10 · Kiran Siddique · 2023-BCS-052 · DevOps (CS-649)**

</div>
