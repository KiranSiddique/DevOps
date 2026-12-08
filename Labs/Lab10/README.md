<div align="center">

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Compose](https://img.shields.io/badge/Docker%20Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

# 🧩 Lab 10: Multi-Container Applications with Docker Compose

![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)
![Tasks](https://img.shields.io/badge/Tasks-7%2F7-blue?style=flat-square)
![Screenshots](https://img.shields.io/badge/Screenshots-25-orange?style=flat-square)
![Course](https://img.shields.io/badge/Course-DevOps%20CS--649-purple?style=flat-square)

**Student:** Kiran Siddique · **Reg No.:** 2023-BCS-052 · **GitHub:** KiranSiddique · **Section:** A
**Instructor:** Sir Waqas Saleem · **Path:** `DevOps/Labs/Lab10/`

</div>

---

## 🗺️ Contents

- [🎯 Overview](#-overview)
- [🖥️ Environment](#️-environment)
- [🧰 Tools and Technologies](#-tools-and-technologies)
- [🧠 Concepts Learned](#-concepts-learned)
- [📸 Task Walkthrough](#-task-walkthrough)
- [🐞 Errors Faced and Solutions](#-errors-faced-and-solutions)
- [💡 Key Takeaways](#-key-takeaways)
- [📁 Folder Structure](#-folder-structure)

---

## 🎯 Overview

This lab uses **Docker Compose** to define and run multi-container applications from one file. Each task adds one idea, from a two-service network to a full Node.js app with a database.

**Progress:** `██████████████████████` **100%** (7 of 7 tasks)

| Task | Topic | Key Compose feature | Status |
|:---:|---|---|:---:|
| 1 | Ubuntu and NGINX on one network | `services`, `container_name`, `ports` | ✅ |
| 2 | Build and run a Flask image | `build`, `ports` | ✅ |
| 3 | Live code sync into a running container | `develop: watch` | ✅ |
| 4 | Visit counter with Redis | `depends_on`, service name as hostname | ✅ |
| 5 | Split configuration across two files | `include` | ✅ |
| 6 | WordPress backed by MariaDB | named volumes, `down -v` | ✅ |
| 7 | Node.js app with MongoDB and Mongo Express | Git branch clone, `up --build`, `logs` | ✅ |

---

## 🖥️ Environment

| Item | Value |
|---|---|
| Server | Ubuntu server, accessed over SSH from Windows |
| User / Host | `kiransiddique` / `ubuntu` |
| IP address | `192.168.232.131` |
| Working directory | `~/DevOps/Labs/Lab10/TaskN` |
| Ports | 🟢 9000 NGINX · 🔵 8000 Flask · 🟠 80 WordPress · 🟣 8080 Mongo Express · 🟡 3000 Node.js · ⚫ 27017 MongoDB |

---

## 🧰 Tools and Technologies

| Tool | Purpose in this lab | Task |
|---|---|:---:|
| ![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white) | Containers, images, networks | 1–7 |
| ![Compose](https://img.shields.io/badge/-Compose%20v2-2496ED?logo=docker&logoColor=white) | Multi-service projects (`compose.yaml`) | 1–7 |
| ![Ubuntu](https://img.shields.io/badge/-Ubuntu-E95420?logo=ubuntu&logoColor=white) | Host server and `ubuntu` base image | 1 |
| ![NGINX](https://img.shields.io/badge/-NGINX-009639?logo=nginx&logoColor=white) | Web server reached by name and port | 1 |
| ![Python](https://img.shields.io/badge/-Python%203.10-3776AB?logo=python&logoColor=white) | Flask app runtime (`python:3.10-alpine`) | 2–5 |
| ![Flask](https://img.shields.io/badge/-Flask-000000?logo=flask&logoColor=white) | Web framework for the counter app | 2–5 |
| ![Redis](https://img.shields.io/badge/-Redis-DC382D?logo=redis&logoColor=white) | In-memory store for `INCR` counter | 4–5 |
| ![MariaDB](https://img.shields.io/badge/-MariaDB-003545?logo=mariadb&logoColor=white) | Database behind WordPress | 6 |
| ![WordPress](https://img.shields.io/badge/-WordPress-21759B?logo=wordpress&logoColor=white) | CMS installed in the browser | 6 |
| ![Node.js](https://img.shields.io/badge/-Node.js-339933?logo=nodedotjs&logoColor=white) | Profile app (staging branch) | 7 |
| ![MongoDB](https://img.shields.io/badge/-MongoDB-47A248?logo=mongodb&logoColor=white) | Document database for the app | 7 |
| ![Mongo Express](https://img.shields.io/badge/-Mongo%20Express-47A248?logo=mongodb&logoColor=white) | Web admin UI for MongoDB | 7 |
| ![Git](https://img.shields.io/badge/-Git-F05032?logo=git&logoColor=white) | Clone one branch with `--single-branch` | 7 |
| ![Linux](https://img.shields.io/badge/-Linux%20CLI-FCC624?logo=linux&logoColor=black) | `ls`, `cat`, `mkdir`, `cp`, `nano` | 1–7 |
| ![VMware](https://img.shields.io/badge/-VMware-607078?logo=vmware&logoColor=white) | Ubuntu VM in VMware Workstation | Setup |
| ![GitHub](https://img.shields.io/badge/-GitHub-181717?logo=github&logoColor=white) | Repository `DevOps`, folder `Labs/Lab10` | Submission |

### 🔧 Compose features used

| Feature | Example | Why |
|---|---|---|
| 🧱 Services | `services: web:` | One block per container |
| 🏷️ Container name | `container_name: nginx_container` | Fixed, predictable name |
| 🔌 Port mapping | `"8000:5000"` | Host port to container port |
| 🛠️ Build | `build: .` | Build the image from the Dockerfile |
| 👀 Watch | `develop: watch` + `action: sync` | Live code sync, no rebuild |
| 🔗 Dependency | `depends_on: - redis` | Start Redis first |
| 📥 Include | `include: - infra.yaml` | Load another file into the project |
| 💾 Named volume | `db_data:/var/lib/mysql` | Data survives container removal |
| 📜 Logs | `docker compose logs --tail 5` | Check service output |
| 🧹 Cleanup | `docker compose down -v` | Remove containers, network, volumes |

---

## 🧠 Concepts Learned

<details open>
<summary><b>🟦 1. Services talk by name</b></summary>

Compose puts every service on one network and gives it a hostname equal to its service name. Flask reached Redis at `redis:6379`, and WordPress reached MariaDB at `db`. No IP addresses were needed.

</details>

<details open>
<summary><b>🟩 2. Ports: host and container</b></summary>

`"9000:80"` means host port 9000 forwards to port 80 inside the container. The browser uses the host port; containers use each other's internal ports.

</details>

<details open>
<summary><b>🟨 3. Watch vs rebuild</b></summary>

With `develop: watch`, editing `app.py` synced the file into `/code`, and Flask's debug reloader picked up the change. Watch prints `Syncing service "web" after 1 changes were detected`.

</details>

<details open>
<summary><b>🟧 4. include keeps files small</b></summary>

`infra.yaml` defines only Redis. `compose.yaml` includes it and defines Flask, so one `docker compose up` runs both as one project.

</details>

<details open>
<summary><b>🟥 5. Data outlives containers</b></summary>

Named volumes keep the database and WordPress files after containers stop. `down -v` deletes them, which is why the WordPress dashboard was captured before cleanup.

</details>

<details open>
<summary><b>🟪 6. Git branches for deployment</b></summary>

`git clone --branch staging --single-branch` downloads only the staging branch, so the Node.js app matches the environment the lab asks for.

</details>

---

## 📸 Task Walkthrough

### 🟦 Task 1: NGINX and Ubuntu with Compose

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

- **Inside Ubuntu:** `curl http://nginx_container` returned the NGINX HTML, and `ping nginx_container` got replies with 0% loss.
- **Browser:** `http://192.168.232.131:9000` showed the Welcome to nginx! page.

| Compose file | Ports and services running |
|---|---|
| [![compose.yaml](screenshots/task1_compose_yaml.png)](screenshots/task1_compose_yaml.png) | [![ps](screenshots/task1_compose_ps.png)](screenshots/task1_compose_ps.png) |

| curl from Ubuntu | ping by name |
|---|---|
| [![curl](screenshots/task1_nginx_curl.png)](screenshots/task1_nginx_curl.png) | [![ping](screenshots/task1_nginx_ping.png)](screenshots/task1_nginx_ping.png) |

| Browser on port 9000 |
|---|
| [![web](screenshots/task1_nginx_webpage.png)](screenshots/task1_nginx_webpage.png) |

---

### 🟩 Task 2: Flask with Compose

`app.py` returns `Flask inside Docker!!`. The Dockerfile uses `python:3.10-alpine` and runs `flask run --debug`.

```bash
cd ~/DevOps/Labs/Lab10/Task2
docker compose up -d
docker compose ps
docker compose down
```

| Service running (8000→5000) | Page on port 8000 |
|---|---|
| [![ps](screenshots/task2_compose_ps.png)](screenshots/task2_compose_ps.png) | [![web](screenshots/task2_flask_webpage.png)](screenshots/task2_flask_webpage.png) |

[![down](screenshots/task2_compose_down.png)](screenshots/task2_compose_down.png)

---

### 🟨 Task 3: Compose Watch

```yaml
develop:
  watch:
    - action: sync
      path: .
      target: /code
```

I changed the return text to `Flask updated with Compose Watch!`. Watch synced `/code/app.py` and Flask reloaded.

| Watch output | Updated page |
|---|---|
| [![watch](screenshots/task3_compose_watch.png)](screenshots/task3_compose_watch.png) | [![updated](screenshots/task3_flask_updated_page.png)](screenshots/task3_flask_updated_page.png) |

---

### 🟥 Task 4: Flask and Redis visit counter

```python
cache = redis.Redis(host='redis', port=6379)
count = cache.incr('hits')
```

`INCR` created `hits` at 1 and increased it on every refresh. `depends_on: - redis` starts Redis first.

| Services running | First visit |
|---|---|
| [![ps](screenshots/task4_compose_ps.png)](screenshots/task4_compose_ps.png) | [![first](screenshots/task4_counter_first_visit.png)](screenshots/task4_counter_first_visit.png) |

| After refresh | Stop |
|---|---|
| [![refresh](screenshots/task4_counter_after_refresh.png)](screenshots/task4_counter_after_refresh.png) | [![down](screenshots/task4_compose_down.png)](screenshots/task4_compose_down.png) |

---

### 🟪 Task 5: include with two Compose files

- `infra.yaml`: Redis only.
- `compose.yaml`: `include: - infra.yaml`, plus the Flask `web` service.

| Both files | Counter with include |
|---|---|
| [![files](screenshots/task5_compose_files.png)](screenshots/task5_compose_files.png) | [![counter](screenshots/task5_counter_page.png)](screenshots/task5_counter_page.png) |

[![down](screenshots/task5_compose_down.png)](screenshots/task5_compose_down.png)

---

### 🟧 Task 6: WordPress and MariaDB

```yaml
db:
  image: mariadb:10.6.4-focal
  volumes:
    - db_data:/var/lib/mysql
wordpress:
  image: wordpress:latest
  ports:
    - "80:80"
  volumes:
    - wp_data:/var/www/html
```

WordPress reached MariaDB at host `db`. I completed the installer with my own admin login (the password is not in the screenshot), then ran `docker compose down -v`, which removed both volumes.

| Services running | WordPress dashboard |
|---|---|
| [![ps](screenshots/task6_compose_ps.png)](screenshots/task6_compose_ps.png) | [![dash](screenshots/task6_wordpress_dashboard.png)](screenshots/task6_wordpress_dashboard.png) |

[![volumes](screenshots/task6_compose_down_volumes.png)](screenshots/task6_compose_down_volumes.png)

---

### 🟫 Task 7: Node.js app with MongoDB and Mongo Express

```bash
git clone --branch staging --single-branch https://github.com/WaqasSaleem97/nodejs-app.git ~/nodejs-app-staging
cd ~/nodejs-app-staging
docker compose up -d --build
docker compose ps
docker compose logs --tail 5
docker compose down -v
```

- **Services:** `my-app` (port 3000), `mongo` (27017), `mongo-express` (8080), all `Up`.
- **Mongo Express:** `http://192.168.232.131:8080`, login `admin` / `pass`, lists the `admin`, `config`, and `local` databases.
- **Profile app:** `http://192.168.232.131:3000` shows the user profile page.
- **Logs:** `my-app | app listening on port 3000!`.
- **Cleanup:** `down -v` removed the containers, the project network, and the `nodejs-app-staging_mongo-data` volume.

| Services running | Mongo Express |
|---|---|
| [![ps](screenshots/task7_compose_ps.png)](screenshots/task7_compose_ps.png) | [![me](screenshots/task7_mongo_express_webpage.png)](screenshots/task7_mongo_express_webpage.png) |

| Profile app | Logs |
|---|---|
| [![profile](screenshots/task7_profile_webpage.png)](screenshots/task7_profile_webpage.png) | [![logs](screenshots/task7_compose_logs.png)](screenshots/task7_compose_logs.png) |

[![down](screenshots/task7_compose_down_volumes.png)](screenshots/task7_compose_down_volumes.png)

---

## 🐞 Errors Faced and Solutions

<details>
<summary>❌ <b>1. Pasted commands added <code>^[[2~</code> and failed</b></summary>

- **Where:** Tasks 1 to 6, whenever a command was pasted into the terminal.
- **Cause:** Paste added escape characters, so commands ran with broken text (`nano: command not found`, `unknown docker command`).
- **Fix:** Type commands by hand, run `clear` before each screenshot.
- **Lesson:** Read the command before pressing Enter.

</details>

<details>
<summary>❌ <b>2. Compose file saved with a corrupted name</b></summary>

- **Where:** Task 5.
- **Cause:** A paste put `^[[2~` into the filename, creating `compose.yaml$'\033''[2~`. `docker compose up` then reported `no configuration file provided`.
- **Fix:** `rm -f compose.yaml*`, then `nano compose.yaml` and type the content again.
- **Lesson:** Run `ls` after creating files to check names.

</details>

<details>
<summary>❌ <b>3. Two packages on one line in requirements.txt</b></summary>

- **Where:** Task 4.
- **Cause:** `flask redis` was typed on a single line. pip reads that as one package name, so the build fails.
- **Fix:** One package per line: `flask` and `redis`.
- **Lesson:** Check requirements files with `cat` before building.

</details>

<details>
<summary>❌ <b>4. Conflict: container name already in use</b></summary>

- **Where:** Task 1 (`container2`) and Task 5 (`mongodb` from Lab 8).
- **Cause:** Stopped containers keep their names until removed.
- **Fix:** Run `docker rm container2` before reusing the name. Rename old data-holding containers instead of deleting them.
- **Lesson:** `docker ps -a` shows stopped containers too.

</details>

<details>
<summary>❌ <b>5. Ports still in use from the previous task</b></summary>

- **Where:** Tasks 2 to 5, all using port 8000.
- **Cause:** The previous task's service was still running.
- **Fix:** Run `docker compose down` in the old folder before starting the next one.
- **Lesson:** Only one task should hold a port at a time.

</details>

<details>
<summary>❌ <b>6. Commands run in the wrong folder</b></summary>

- **Where:** Task 7, when the clone had not finished.
- **Cause:** `cd ~/nodejs-app-staging` failed because the folder did not exist yet, so `docker compose` ran with no compose file.
- **Fix:** Confirm the clone finished (`Receiving objects: 100%` and the prompt returned), then `cd` into the folder and check with `ls`.
- **Lesson:** Check the folder before running a Compose command.

</details>

<details>
<summary>❌ <b>7. Disk space was almost full</b></summary>

- **Where:** Task 7, before building.
- **Cause:** Unused Docker images and build cache took most of the free space.
- **Fix:** Checked usage with `docker system df`, then removed unused images and build cache with `docker image prune -a` and `docker builder prune -a`. Running containers and named volumes were not touched.
- **Lesson:** Run `docker system df` before large builds.

</details>

<details>
<summary>❌ <b>8. Mongo Express showed no data at first</b></summary>

- **Where:** Task 7.
- **Cause:** Mongo Express starts before MongoDB is ready, so early requests can fail.
- **Fix:** Wait a few seconds, then refresh. The logs show Mongo Express connecting to `mongodb` once MongoDB is up.
- **Lesson:** Check `docker compose logs` when a page does not load.

</details>

---

## 💡 Key Takeaways

- 🧭 **One file, many services.** `compose.yaml` describes the whole app, so one command starts and stops it.
- 🏷️ **Service names are hostnames.** Use `redis`, `db`, and `mongodb` in code instead of IP addresses.
- 🔁 **Watch saves time.** Syncing a code change is faster than rebuilding the image.
- 📦 **include keeps configuration clean.** Shared infrastructure can live in its own file.
- 💾 **Volumes hold the data.** Use `down` to keep it and `down -v` only when you are finished.
- 🔍 **Check before you remove.** `ps`, `logs`, and `docker system df` show what is running and what is taking space.

> ⚠️ **Security:** The lab's MongoDB and Mongo Express use simple credentials and publish ports to the host. Keep those ports closed to the internet, and stop the project when finished.

---

## 📁 Folder Structure

```
DevOps/
└── Labs/
    └── Lab10/
        ├── README.md
        ├── Lab10_Solution.pdf
        │
        ├── Task1/
        │   └── compose.yaml
        │
        ├── Task2/
        │   ├── app.py
        │   ├── requirements.txt
        │   ├── Dockerfile
        │   └── compose.yaml
        │
        ├── Task3/
        │   ├── app.py
        │   ├── requirements.txt
        │   ├── Dockerfile
        │   └── compose.yaml
        │
        ├── Task4/
        │   ├── app.py
        │   ├── requirements.txt
        │   ├── Dockerfile
        │   └── compose.yaml
        │
        ├── Task5/
        │   ├── app.py
        │   ├── requirements.txt
        │   ├── Dockerfile
        │   ├── infra.yaml
        │   └── compose.yaml
        │
        ├── Task6/
        │   └── compose.yaml
        │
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

### 🗂️ Files at a glance

| Folder | Files | Purpose |
|:---:|---|---|
| 🛠️ `Task1` | `compose.yaml` | Ubuntu and NGINX services |
| 🐍 `Task2` | `app.py`, `requirements.txt`, `Dockerfile`, `compose.yaml` | Flask image on port 8000 |
| 👀 `Task3` | same four files, with `develop: watch` | Live code sync |
| 🔴 `Task4` | same four files, plus Redis | Visit counter |
| 🧩 `Task5` | `app.py`, `requirements.txt`, `Dockerfile`, `infra.yaml`, `compose.yaml` | Redis split with `include` |
| 🌐 `Task6` | `compose.yaml` | WordPress and MariaDB |
| 📕 Root | `README.md`, `Lab10_Solution.pdf` | Documentation and report |

### 🖼️ Screenshots at a glance

| Task | Count | What they show |
|:---:|:---:|---|
| 1 | 5 | Compose file, `ps`, `curl`, `ping`, NGINX page |
| 2 | 3 | `ps`, Flask page, `down` |
| 3 | 2 | Watch sync output, updated page |
| 4 | 4 | `ps`, first visit, after refresh, `down` |
| 5 | 3 | Both YAML files, counter, `down` |
| 6 | 3 | `ps`, WordPress dashboard, `down -v` |
| 7 | 5 | `ps`, Mongo Express, profile app, logs, `down -v` |

---

<div align="center">

![Lab](https://img.shields.io/badge/Lab%2010-Completed-success?style=for-the-badge)
![Made with](https://img.shields.io/badge/Made%20with-Docker%20Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**Kiran Siddique · 2023-BCS-052 · DevOps (CS-649)**

</div>
