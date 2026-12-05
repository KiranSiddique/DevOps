<div align="center">

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)

# 🐳 Lab 09: Docker Volumes and Data Persistence

![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)
![Tasks](https://img.shields.io/badge/Tasks-6%2F6-blue?style=flat-square)
![Screenshots](https://img.shields.io/badge/Screenshots-13-orange?style=flat-square)
![Course](https://img.shields.io/badge/Course-DevOps%20CS--649-purple?style=flat-square)

**Student:** Kiran Siddique · **Reg No.:** 2023-BCS-052 · **GitHub:** KiranSiddique · **Instructor:** Sir Waqas Saleem · **Section:** A

</div>

---

## 🗺️ Table of Contents

- [🎯 Overview](#-overview)
- [🧰 Tools and Technologies](#-tools-and-technologies)
- [🧠 Concepts Learned](#-concepts-learned)
- [📸 Task-by-Task Walkthrough](#-task-by-task-walkthrough)
- [🐞 Errors Faced and Solutions](#-errors-faced-and-solutions)
- [💡 Key Takeaways](#-key-takeaways)
- [📁 Folder Structure](#-folder-structure)

---

## 🎯 Overview

This lab shows how Docker keeps data **outside** a container, so it survives when containers stop, are removed, or are replaced.

**Progress:** `██████████████████████` **100%** (6 of 6 tasks)

| Task | Topic | Status |
|:---:|---|:---:|
| 1 | Volume declared with `VOLUME`, shared with `--volumes-from` | ✅ Done |
| 2 | Anonymous volume created at runtime with `-v /data` | ✅ Done |
| 3 | Bind mount: host folder `~/host` shared with a container | ✅ Done |
| 4 | Named volume `shared-data` shared by temporary containers | ✅ Done |
| 5 | MongoDB data kept in `mongo-data` after replacing the container | ✅ Done |
| 6 | Inspect volume files, check dependencies, remove and prune | ✅ Done |

---

## 🧰 Tools and Technologies

Each tool below is linked to the task where I used it.

| Tool / Technology | What it is | How I used it | Task |
|---|---|---|:---:|
| ![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white) | Container platform | Built and ran containers, created volumes, bind mounts | 1 to 6 |
| ![Ubuntu](https://img.shields.io/badge/-Ubuntu-E95420?logo=ubuntu&logoColor=white) | Linux distribution | Base image in the Dockerfile and the host server | 1 to 6 |
| ![MongoDB](https://img.shields.io/badge/-MongoDB-47A248?logo=mongodb&logoColor=white) | NoSQL database | Stored a document in the `mongo-data` volume | 5 |
| ![mongosh](https://img.shields.io/badge/-mongosh-13AA52?logo=mongodb&logoColor=white) | MongoDB shell | Inserted and queried documents with `docker exec` | 5 |
| ![Linux](https://img.shields.io/badge/-Linux-FCC624?logo=linux&logoColor=black) | Operating system | Commands like `ls`, `cat`, `mkdir`, `touch`, `sudo` | 1 to 6 |
| ![Bash](https://img.shields.io/badge/-Bash-4EAA25?logo=gnubash&logoColor=white) | Command shell | Ran all commands and `sh -c` inside containers | 1 to 6 |
| ![nano](https://img.shields.io/badge/-nano-4D4D4D?logo=gnu&logoColor=white) | Text editor | Wrote the Task 1 Dockerfile | 1 |
| ![SSH](https://img.shields.io/badge/-SSH-000000?logo=openssh&logoColor=white) | Secure remote login | Connected from Windows to the Ubuntu server | Setup |
| ![VMware](https://img.shields.io/badge/-VMware-607078?logo=vmware&logoColor=white) | Virtualization | Ran the Ubuntu VM in VMware Workstation | Setup |
| ![Git](https://img.shields.io/badge/-Git-F05032?logo=git&logoColor=white) | Version control | Tracked the lab files | Submission |
| ![GitHub](https://img.shields.io/badge/-GitHub-181717?logo=github&logoColor=white) | Code hosting | Uploaded the `Labs/Lab09` folder to the `DevOps` repo | Submission |
| ![Docker Hub](https://img.shields.io/badge/-Docker%20Hub-2496ED?logo=docker&logoColor=white) | Image registry | Pulled `ubuntu` and `mongo` images | 1, 5 |

### 🔧 Docker features used

| Feature | Command or option | Purpose |
|---|---|---|
| 📦 Volume declaration | `VOLUME ["/myvolume1"]` | Declares a data path in the Dockerfile |
| 🔗 Shared volumes | `--volumes-from` | Gives a new container another container's volumes |
| 🏷️ Named volume | `-v shared-data:/data` | Volume with a name you choose |
| 🧾 Anonymous volume | `-v /data` | Volume with a generated name |
| 🪞 Bind mount | `-v ~/host:/data` | Maps a host folder into a container |
| 🧹 Auto-remove | `--rm` | Deletes a container after its command finishes |
| 🌐 Port publishing | `-p 27017:27017` | Makes a container port reachable from the host |
| 🔍 Inspect | `docker inspect --format` | Shows mount details as JSON |
| 🔎 Filter | `docker ps -a --filter volume=` | Finds containers that use a volume |
| 🗑️ Prune | `docker volume prune` | Removes unused anonymous volumes |

---

## 🧠 Concepts Learned

<details open>
<summary><b>🟦 1. Why volumes exist</b></summary>

A container's filesystem is temporary. Anything written to its writable layer is lost when the container is removed. A **volume** is storage managed by Docker outside the container, so the data stays available.

</details>

<details open>
<summary><b>🟩 2. Three ways to attach storage</b></summary>

| Type | Example | Managed by | Used in |
|---|---|---|---|
| 🟣 **Anonymous volume** | `-v /data` | Docker (generated name) | Tasks 1, 2 |
| 🟢 **Named volume** | `-v shared-data:/data` | Docker (your name) | Tasks 4, 5 |
| 🟠 **Bind mount** | `-v ~/host:/data` | You (a host folder) | Task 3 |

</details>

<details open>
<summary><b>🟨 3. Sharing a volume between containers</b></summary>

`--volumes-from container1` gives a new container the same volumes as `container1`. The second container read `myfile` even after the first had stopped. Volumes are not tied to a running container.

</details>

<details open>
<summary><b>🟥 4. Declaring a volume in a Dockerfile</b></summary>

`VOLUME` tells Docker that a path is meant to hold data. When a container starts from the image, Docker creates a volume at that path. My Dockerfile declared `/myvolume1`.

</details>

<details open>
<summary><b>🟪 5. Temporary containers with <code>--rm</code></b></summary>

`--rm` deletes a container when its command finishes. In Task 4 this kept things clean, while the named volume `shared-data` stayed.

</details>

<details open>
<summary><b>🟫 6. Databases and persistence</b></summary>

MongoDB stores its files in `/data/db`. Mounting a named volume there keeps the data outside the container. After I removed the container and started `mongodb-new` on the same volume, the document was still there.

</details>

<details open>
<summary><b>⬛ 7. Cleaning up safely</b></summary>

- `docker ps -a --filter volume=NAME` shows which containers still use a volume.
- `docker volume ls --filter dangling=true` lists volumes no container references.
- `docker volume prune` removes unused **anonymous** volumes only, after asking for confirmation.

</details>

---

## 📸 Task-by-Task Walkthrough

### 🟦 Task 1: Share a Docker Volume Between Containers

**What I did:** Wrote a Dockerfile that declares `/myvolume1`, built `volume-demo`, wrote `Data` to `myfile` from `container1`, inspected its mount, and read the file from `container2`.

```dockerfile
FROM ubuntu
VOLUME ["/myvolume1"]
CMD ["/bin/bash"]
```

```bash
docker build -t volume-demo .
docker run -it --name container1 volume-demo /bin/bash
docker inspect container1 --format '{{json .Mounts}}'
docker run -it --name container2 --volumes-from container1 ubuntu /bin/bash
```

| 🔨 Image build | ✍️ Container 1 writes |
|---|---|
| [![Build](screenshots/task1_image_build.png)](screenshots/task1_image_build.png) | [![Write](screenshots/task1_container1_write.png)](screenshots/task1_container1_write.png) |

| 🔍 Volume inspect | 📖 Container 2 reads |
|---|---|
| [![Inspect](screenshots/task1_volume_inspect.png)](screenshots/task1_volume_inspect.png) | [![Read](screenshots/task1_container2_read.png)](screenshots/task1_container2_read.png) |

> 💡 Click any screenshot to open it full size.

---

### 🟩 Task 2: Anonymous Volume

**What I did:** Created `anonymous` with `-v /data`, wrote `anonymous.txt`, and read it from `container3` with `--volumes-from`.

```bash
docker run -it --name anonymous -v /data --privileged ubuntu /bin/bash
docker run -it --name container3 --volumes-from anonymous ubuntu /bin/bash
cat /data/anonymous.txt   # Anonymous
```

[![Anonymous volume](screenshots/task2_anonymous_volume.png)](screenshots/task2_anonymous_volume.png)

---

### 🟧 Task 3: Bind Mount

**What I did:** Mounted the host folder `~/host` at `/data` in container `hc`. The file created inside the container appeared on the host.

```bash
mkdir -p ~/host
docker run -it --name hc -v ~/host:/data --privileged ubuntu /bin/bash
# inside: cd /data; touch test.txt; echo "Test Data" >> test.txt
ls ~/host
cat ~/host/test.txt
```

[![Bind mount](screenshots/task3_bind_mount.png)](screenshots/task3_bind_mount.png)

---

### 🟨 Task 4: Named Volume

**What I did:** Created `shared-data`. One temporary container wrote `hello`, and another read it. Both used `--rm`, but the volume stayed.

```bash
docker volume create shared-data
docker run --rm -v shared-data:/data ubuntu sh -c 'echo hello > /data/message.txt'
docker run --rm -v shared-data:/data ubuntu cat /data/message.txt   # hello
```

[![Named volume](screenshots/task4_named_volume.png)](screenshots/task4_named_volume.png)

---

### 🟩 Task 5: MongoDB Persistence

**What I did:** Ran MongoDB with `mongo-data` at `/data/db`, inserted a document, removed the container, started `mongodb-new` on the same volume, and queried the document.

```bash
docker rename mongodb mongodb-lab8-old
docker run -d --name mongodb -v mongo-data:/data/db -p 27017:27017 mongo
docker exec mongodb mongosh --quiet --eval 'db.demo.insertOne({course:"Docker"})'
docker rm -f mongodb
docker run -d --name mongodb-new -v mongo-data:/data/db mongo
docker exec mongodb-new mongosh --quiet --eval 'db.demo.find().toArray()'
```

**Result:** `{ course: 'Docker' }` came back, so the data survived.

| 📥 Insert | ♻️ Persistence |
|---|---|
| [![Insert](screenshots/task5_mongodb_insert.png)](screenshots/task5_mongodb_insert.png) | [![Persistence](screenshots/task5_mongodb_persistence.png)](screenshots/task5_mongodb_persistence.png) |

---

### 🟥 Task 6: Inspect and Clean Up Volumes

**What I did:** Found the host path of each volume, inspected files, checked dependencies, removed `shared-data`, and pruned unused anonymous volumes.

```bash
docker volume inspect shared-data
sudo ls /var/lib/docker/volumes/shared-data/_data      # message.txt
sudo ls /var/lib/docker/volumes/mongo-data/_data       # WiredTiger, journal, storage.bson ...
docker ps -a --filter volume=shared-data               # no containers
docker volume rm shared-data
docker volume prune                                    # y: 5 anonymous volumes, 249.1MB
```

| 📂 Shared data | 🍃 MongoDB data |
|---|---|
| [![Shared](screenshots/task6_shared_data_inspect.png)](screenshots/task6_shared_data_inspect.png) | [![Mongo](screenshots/task6_mongo_data_inspect.png)](screenshots/task6_mongo_data_inspect.png) |

| 🗑️ Volume removal | 🧹 Prune |
|---|---|
| [![Remove](screenshots/task6_volume_remove.png)](screenshots/task6_volume_remove.png) | [![Prune](screenshots/task6_volume_prune.png)](screenshots/task6_volume_prune.png) |

---

## 🐞 Errors Faced and Solutions

<details>
<summary>❌ <b>1. <code>Conflict: container name "/container2" is already in use</code></b></summary>

- **Where:** Task 1, running `container2` a second time.
- **Cause:** Stopped containers keep their names until removed.
- **Fix:** `docker rm container2`, then run it again.
- **Lesson:** `docker ps -a` shows stopped containers that still hold names.

</details>

<details>
<summary>❌ <b>2. <code>Conflict: container name "/mongodb" is already in use</code></b></summary>

- **Where:** Task 5.
- **Cause:** A stopped MongoDB container from Lab 8 used the name.
- **Fix:** Renamed it with `docker rename mongodb mongodb-lab8-old`, which kept its data.
- **Lesson:** Rename when unsure. Deleting is permanent.

</details>

<details>
<summary>❌ <b>3. Port 27017 availability</b></summary>

- **Where:** Task 5, before publishing the port.
- **Fix:** `docker ps --filter publish=27017` returned nothing, so the port was free.
- **Lesson:** Check ports before using `-p`.

</details>

<details>
<summary>❌ <b><code>docker: command not found</code> with <code>^[[200~</code> before the command</b></summary>

- **Where:** Tasks 2 and 4.
- **Cause:** Pasting into the terminal added escape characters, so the shell read a broken command name.
- **Fix:** Typed the commands by hand, then ran `clear` before screenshots.
- **Lesson:** Check for stray characters before blaming Docker.

</details>

<details>
<summary>❌ <b><code>^[[2~</code> characters inside nano</b></summary>

- **Where:** Task 1, writing the Dockerfile.
- **Cause:** The Insert and Delete keys sent escape sequences to the editor.
- **Fix:** Checked the file with `cat Dockerfile`. The three lines were correct.
- **Lesson:** Verify a file with `cat` after editing.

</details>

<details>
<summary>❌ <b><code>ls: cannot access '/root/host'</code></b></summary>

- **Where:** Task 3.
- **Cause:** I ran `ls ~/host` inside the container, where `~` is `/root`.
- **Fix:** Ran the command at the host prompt, `kiransiddique@ubuntu:~$`.
- **Lesson:** `root@...:/#` means a container. `user@ubuntu:~$` means the host.

</details>

<details>
<summary>❌ <b>Container stopped instead of detaching</b></summary>

- **Where:** Task 3.
- **Cause:** I typed `exit`, which stops the container. Ctrl+P, Ctrl+Q detaches and keeps it running.
- **Fix:** The file was safe on the host. The container can be restarted with `docker start -ai hc`.
- **Lesson:** Bind-mounted data survives both `exit` and detach.

</details>

<details>
<summary>❌ <b><code>hello</code> not visible in the first read</b></summary>

- **Where:** Task 4.
- **Cause:** The first run was not captured cleanly, and the paste had added escape characters.
- **Fix:** Cleared the screen and ran the read again. The output was `hello`.
- **Lesson:** Confirm the output on screen before taking the screenshot.

</details>

<details>
<summary>❌ <b>Placeholder <code>CONTAINER_NAME</code> errors</b></summary>

- **Where:** Task 6 screenshot.
- **Cause:** I ran the placeholder from the instructions without replacing it.
- **Fix:** Used the real check, `docker ps -a --filter volume=shared-data`, which returned no containers.
- **Lesson:** Replace placeholders before running commands.

</details>

<details>
<summary>❌ <b><code>No such volume</code> after removal</b></summary>

- **Where:** Task 6, after `shared-data` was deleted.
- **Cause:** The volume no longer existed.
- **Fix:** Expected result. Use `docker volume ls` before and after a change to confirm it.
- **Lesson:** Check the state before and after a change.

</details>

---

## 💡 Key Takeaways

- 🧱 **Data lives outside the container.** Volumes and bind mounts keep data when containers stop or are replaced.
- 🎯 **Pick the right storage.** Anonymous volumes for throwaway data, named volumes for databases, bind mounts when the host needs the files.
- 🖥️ **Read the prompt.** `root@...:/#` is inside a container. `user@ubuntu:~$` is the host.
- 🔍 **Inspect before deleting.** `docker volume inspect`, `docker ps -a --filter volume=`, and `docker volume ls --filter dangling=true` show what is safe to remove.
- 🏷️ **Rename instead of delete when unsure.** This saved the Lab 8 MongoDB data.
- ✅ **Verify, don't assume.** `cat` the files and read the output before screenshots.

> ⚠️ **Security:** The lab's MongoDB has no authentication and publishes port 27017. Keep it closed to the internet, and remove `-p 27017:27017` when finished. `--privileged` was in the lab for Tasks 2 and 3, but these tasks don't need it.

---

## 📁 Folder Structure

```
Labs/Lab09/
├── 📄 README.md
├── 📕 Lab9_Solution.pdf
├── 🛠️ task1/
│   └── 🐳 Dockerfile
└── 🖼️ screenshots/
    ├── task1_image_build.png
    ├── task1_container1_write.png
    ├── task1_volume_inspect.png
    ├── task1_container2_read.png
    ├── task2_anonymous_volume.png
    ├── task3_bind_mount.png
    ├── task4_named_volume.png
    ├── task5_mongodb_insert.png
    ├── task5_mongodb_persistence.png
    ├── task6_shared_data_inspect.png
    ├── task6_mongo_data_inspect.png
    ├── task6_volume_remove.png
    └── task6_volume_prune.png
```

---

<div align="center">

![Lab](https://img.shields.io/badge/Lab%2009-Completed-success?style=for-the-badge)
![Made with](https://img.shields.io/badge/Made%20with-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**Kiran Siddique · 2023-BCS-052 · DevOps (CS-649)**

</div>
