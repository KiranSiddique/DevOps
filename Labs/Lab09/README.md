<div align="center">

# 🐳 Lab 09: Docker Volumes and Data Persistence

**Course:** DevOps (CS-649 Cloud DevOps) · **Instructor:** Sir Waqas Saleem · **Section:** A

| Student | Registration No. | GitHub | Repository Path |
|---|---|---|---|
| Kiran Siddique | 2023-BCS-052 | KiranSiddique | `DevOps/Labs/Lab09/` |

</div>

---

## 📌 Table of Contents

1. [Overview](#-overview)
2. [Environment](#-environment)
3. [Concepts Learned](#-concepts-learned)
4. [Tools and Commands Used](#-tools-and-commands-used)
5. [Task-by-Task Walkthrough](#-task-by-task-walkthrough)
6. [Errors Faced and Solutions](#-errors-faced-and-solutions)
7. [Key Takeaways](#-key-takeaways)
8. [Folder Structure](#-folder-structure)

---

## 🎯 Overview

This lab shows how Docker keeps data **outside** a container's writable layer, so data survives when containers stop, are removed, or are replaced. I worked through six tasks:

| Task | Topic | Result |
|---|---|---|
| 1 | Declare a volume with `VOLUME`, share it with `--volumes-from` | ✅ Completed |
| 2 | Anonymous volume created at runtime with `-v /data` | ✅ Completed |
| 3 | Bind mount: host folder `~/host` shared with a container | ✅ Completed |
| 4 | Named volume `shared-data` shared between temporary containers | ✅ Completed |
| 5 | MongoDB data kept in `mongo-data` after replacing the container | ✅ Completed |
| 6 | Inspect volume files, check dependencies, remove and prune volumes | ✅ Completed |

---

## 🖥️ Environment

| Item | Value |
|---|---|
| Server | Ubuntu server (accessed over SSH from Windows) |
| User | `kiransiddique` |
| Hostname | `ubuntu` |
| IP address | `192.168.232.131` |
| Working directory | `~/DevOps/Labs/Lab09/task1` |
| Images used | `ubuntu`, `volume-demo` (built by me), `mongo` |

---

## 🧠 Concepts Learned

<details open>
<summary><b>1. Why volumes exist</b></summary>

A container's filesystem is temporary. When a container is removed, anything written to its writable layer is lost. A **volume** is storage managed by Docker that lives outside the container, so the data stays available.

</details>

<details open>
<summary><b>2. Three ways to attach storage</b></summary>

| Type | Example | Who manages it | Used in |
|---|---|---|---|
| **Anonymous volume** | `-v /data` | Docker, with a generated name | Task 1, Task 2 |
| **Named volume** | `-v shared-data:/data` | Docker, with a name you choose | Task 4, Task 5 |
| **Bind mount** | `-v ~/host:/data` | You, a folder on the host | Task 3 |

</details>

<details open>
<summary><b>3. Sharing a volume between containers</b></summary>

`--volumes-from container1` gives a new container the same volumes as `container1`. The second container can read the data even after the first one has stopped. Volumes are not tied to a running container.

</details>

<details open>
<summary><b>4. Declaring a volume in a Dockerfile</b></summary>

The `VOLUME` instruction tells Docker that a path is meant to hold data. When a container starts from the image, Docker creates a volume at that path. My Dockerfile declared `VOLUME ["/myvolume1"]`.

</details>

<details open>
<summary><b>5. Temporary containers with <code>--rm</code></b></summary>

`--rm` removes a container as soon as its command finishes. In Task 4 this kept the containers clean, while the named volume `shared-data` stayed in place.

</details>

<details open>
<summary><b>6. Databases and persistence</b></summary>

A MongoDB container stores its database files in `/data/db`. Mounting a named volume there means the data lives in the volume, not in the container. I removed the MongoDB container, started a new one on the same volume, and the document was still there.

</details>

<details open>
<summary><b>7. Cleaning up safely</b></summary>

- `docker ps -a --filter volume=NAME` shows which containers still use a volume. Check this before removing it.
- `docker volume ls --filter dangling=true` lists volumes that no container references.
- `docker volume prune` removes unused **anonymous** volumes only, and it asks for confirmation.

</details>

---

## 🛠️ Tools and Commands Used

| Category | Tools and commands |
|---|---|
| **Docker CLI** | `docker build`, `run`, `exec`, `inspect`, `ps`, `stop`, `rm`, `rename`, `volume create`, `volume inspect`, `volume ls`, `volume rm`, `volume prune` |
| **Docker options** | `-it`, `-d`, `--name`, `-v`, `--volumes-from`, `--rm`, `-p`, `--filter`, `--format` |
| **Images** | `ubuntu`, `mongo`, `volume-demo` (built from my Dockerfile) |
| **MongoDB** | `mongosh` (run inside the container with `docker exec`) |
| **Linux** | `cd`, `mkdir`, `ls`, `cat`, `echo`, `touch`, `sudo ls /var/lib/docker/volumes` |
| **Editor** | `nano` (to write the Dockerfile) |
| **Remote access** | SSH from a Windows terminal to the Ubuntu VM in VMware Workstation |
| **Version control** | Git and GitHub (repository `DevOps`, folder `Labs/Lab09`) |

---

## 📸 Task-by-Task Walkthrough

### Task 1: Share a Docker Volume Between Containers

**What I did:** Wrote a Dockerfile that declares `/myvolume1` as a volume, built the image `volume-demo`, wrote `Data` into `myfile` from `container1`, inspected its mount, and read the same file from `container2`.

**Dockerfile:**
```dockerfile
FROM ubuntu
VOLUME ["/myvolume1"]
CMD ["/bin/bash"]
```

**Key commands:**
```bash
docker build -t volume-demo .
docker run -it --name container1 volume-demo /bin/bash
docker inspect container1 --format '{{json .Mounts}}'
docker run -it --name container2 --volumes-from container1 ubuntu /bin/bash
```

**What the output proved:** The `Mounts` JSON showed `"Type":"volume"`, `"Destination":"/myvolume1"`, and a host `Source` path. `container2` printed `Data` after `container1` had stopped.

| Image build | Container 1 writes data |
|---|---|
| [![Build](screenshots/task1_image_build.png)](screenshots/task1_image_build.png) | [![Write](screenshots/task1_container1_write.png)](screenshots/task1_container1_write.png) |

| Volume inspect | Container 2 reads data |
|---|---|
| [![Inspect](screenshots/task1_volume_inspect.png)](screenshots/task1_volume_inspect.png) | [![Read](screenshots/task1_container2_read.png)](screenshots/task1_container2_read.png) |

> 💡 Click any screenshot to open it at full size.

---

### Task 2: Create and Reuse an Anonymous Volume

**What I did:** Started a container named `anonymous` with `-v /data`, which created an anonymous volume at `/data`. I wrote `anonymous.txt` there, then `container3` read the file through `--volumes-from anonymous`.

**Key commands:**
```bash
docker run -it --name anonymous -v /data --privileged ubuntu /bin/bash
docker run -it --name container3 --volumes-from anonymous ubuntu /bin/bash
cat /data/anonymous.txt        # Anonymous
```

[![Anonymous volume](screenshots/task2_anonymous_volume.png)](screenshots/task2_anonymous_volume.png)

---

### Task 3: Share Host Files with a Bind Mount

**What I did:** Created `~/host` on the Ubuntu host and mounted it at `/data` inside the container `hc`. A file created inside the container appeared on the host.

**Key commands:**
```bash
mkdir -p ~/host
docker run -it --name hc -v ~/host:/data --privileged ubuntu /bin/bash
# inside: cd /data; touch test.txt; echo "Test Data" >> test.txt
ls ~/host
cat ~/host/test.txt
```

**Result:** `test.txt` and `Test Data` appeared on the host.

[![Bind mount](screenshots/task3_bind_mount.png)](screenshots/task3_bind_mount.png)

---

### Task 4: Share Data Using a Named Volume

**What I did:** Created the named volume `shared-data`. One temporary container wrote `hello` into `message.txt`, and a second temporary container read it. Both used `--rm`, so they were removed after running, but the volume remained.

**Key commands:**
```bash
docker volume create shared-data
docker run --rm -v shared-data:/data ubuntu sh -c 'echo hello > /data/message.txt'
docker run --rm -v shared-data:/data ubuntu cat /data/message.txt   # hello
```

[![Named volume](screenshots/task4_named_volume.png)](screenshots/task4_named_volume.png)

---

### Task 5: Persist MongoDB Data Across Containers

**What I did:** Ran MongoDB with the named volume `mongo-data` mounted at `/data/db`, inserted a document, removed the container, started `mongodb-new` on the same volume, and queried the document.

**Key commands:**
```bash
docker rename mongodb mongodb-lab8-old
docker run -d --name mongodb -v mongo-data:/data/db -p 27017:27017 mongo
docker exec mongodb mongosh --quiet --eval 'db.demo.insertOne({course:"Docker"})'
docker rm -f mongodb
docker run -d --name mongodb-new -v mongo-data:/data/db mongo
docker exec mongodb-new mongosh --quiet --eval 'db.demo.find().toArray()'
```

**Result:** The query returned `{ course: 'Docker' }`, so the data survived the container replacement.

| Insert | Persistence check |
|---|---|
| [![Insert](screenshots/task5_mongodb_insert.png)](screenshots/task5_mongodb_insert.png) | [![Persistence](screenshots/task5_mongodb_persistence.png)](screenshots/task5_mongodb_persistence.png) |

---

### Task 6: Inspect and Clean Up Docker Volumes

**What I did:** Found where Docker stores volume data on the host, inspected `shared-data` and `mongo-data`, checked dependencies, removed `shared-data`, and pruned unused anonymous volumes.

**Key commands:**
```bash
docker volume inspect shared-data
sudo ls /var/lib/docker/volumes/shared-data/_data     # message.txt
docker volume inspect mongo-data
sudo ls /var/lib/docker/volumes/mongo-data/_data      # WiredTiger, journal, storage.bson ...
docker ps -a --filter volume=shared-data              # no containers listed
docker volume rm shared-data
docker volume ls --filter dangling=true
docker volume prune                                   # y, 5 anonymous volumes, 249.1MB reclaimed
```

| Shared data inspect | MongoDB data inspect |
|---|---|
| [![Shared](screenshots/task6_shared_data_inspect.png)](screenshots/task6_shared_data_inspect.png) | [![Mongo](screenshots/task6_mongo_data_inspect.png)](screenshots/task6_mongo_data_inspect.png) |

| Volume removal | Prune |
|---|---|
| [![Remove](screenshots/task6_volume_remove.png)](screenshots/task6_volume_remove.png) | [![Prune](screenshots/task6_volume_prune.png)](screenshots/task6_volume_prune.png) |

---

## 🐞 Errors Faced and Solutions

Every error below happened during the lab. Each one shows what caused it and how I fixed it. Click a section to expand it.

<details>
<summary><b>❌ Error 1: <code>Conflict. The container name "/container2" is already in use</code></b></summary>

**Where:** Task 1, when I ran the `container2` command a second time.

**Cause:** Containers stay in the stopped state after `exit`. The name `container2` was still taken by the first run, so Docker refused to create a new container with that name.

**Solution:**
- The output from the first run was already correct, so I used that for the screenshot.
- To run it again, remove the old container first:
  ```bash
  docker rm container2
  docker run -it --name container2 --volumes-from container1 ubuntu /bin/bash
  ```

**Lesson:** Use `docker ps -a` to see stopped containers that still hold names.

</details>

<details>
<summary><b>❌ Error 2: <code>Conflict. The container name "/mongodb" is already in use</code></b></summary>

**Where:** Task 5, when starting the MongoDB container.

**Cause:** A stopped MongoDB container from Lab 8 used the name `mongodb`. It had exited 47 hours earlier and held no ports.

**Solution:**
1. Checked the container first:
   ```bash
   docker ps -a --filter name=mongodb
   ```
2. I did **not** delete it, because it may hold data. Instead I renamed it:
   ```bash
   docker rename mongodb mongodb-lab8-old
   ```
3. The name `mongodb` was then free, so the Task 5 container started normally.

**Lesson:** Renaming keeps old data safe while freeing the name. Deleting is a final decision and should come only after checking.

</details>

<details>
<summary><b>❌ Error 3: Port 27017 conflict check</b></summary>

**Where:** Task 5, before starting MongoDB.

**Cause:** Port 27017 must be free on the host, otherwise MongoDB cannot be published there.

**Solution:** I checked which container used the port:
```bash
docker ps --filter publish=27017
```
The list was empty, so the port was free.

**Lesson:** Check ports with `docker ps --filter publish=PORT` before publishing them with `-p`.

</details>

<details>
<summary><b>❌ Error 4: <code>docker: command not found</code> and <code>^[[200~</code> in the terminal</summary>

**Where:** Task 2 and Task 4, after pasting commands.

**Cause:** Pasting into the terminal sent extra escape characters (`^[[200~`) with the command. The shell read them as part of the command name, so it could not find `docker`.

**Solution:** I typed the commands by hand instead of pasting them. Before taking a screenshot I also ran `clear` to remove the clutter.

**Lesson:** When a command fails with an odd prefix, check the terminal for escape characters before blaming Docker.

</details>

<details>
<summary><b>❌ Error 5: <code>^[[2~</code> characters in nano while writing the Dockerfile</summary>

**Where:** Task 1, while creating the Dockerfile with `nano`.

**Cause:** The Insert and Delete keys sent escape sequences into the editor's input.

**Solution:** The file was still saved correctly. I checked it with `cat Dockerfile`, which printed the three correct lines, and built the image from it.

**Lesson:** Always verify a file with `cat` after editing it. Don't trust the editor's screen alone.

</details>

<details>
<summary><b>❌ Error 6: <code>ls: cannot access '/root/host': No such file or directory</code></b></summary>

**Where:** Task 3, when I ran `ls ~/host` while still inside the container.

**Cause:** Inside the container, `~` means `/root`, not the host's home folder. The `~/host` folder exists only on the host.

**Solution:** I exited the container's shell with the detach keys, or stopped it, then ran the commands at the host prompt:
```bash
kiransiddique@ubuntu:~/DevOps/Labs/Lab09/task1$ ls ~/host
```

**Lesson:** Look at the prompt before running a command. `root@xxxx:/#` means you're inside a container. `kiransiddique@ubuntu:~$` means you're on the host.

</details>

<details>
<summary><b>❌ Error 7: Container stopped instead of detaching</b></summary>

**Where:** Task 3.

**Cause:** I typed `exit` instead of pressing Ctrl+P then Ctrl+Q. `exit` stops the container, while detach keeps it running.

**Solution:** The file was not lost, because a bind mount stores data in the host folder, not in the container. The file was still on the host. To continue working with the container, I can start it again with `docker start -ai hc`.

**Lesson:**
- `Ctrl+P` then `Ctrl+Q`: leave the container running.
- `exit`: stop the container.
- Bind-mounted data survives either way.

</details>

<details>
<summary><b>❌ Error 8: <code>hello</code> not visible in the first named-volume read</summary>

**Where:** Task 4.

**Cause:** The read command ran, but its output was not captured clearly in the first screenshot. The paste had also added escape characters, so the command was not typed cleanly.

**Solution:** I cleared the screen, typed the commands again, and checked the output:
```bash
docker run --rm -v shared-data:/data ubuntu cat /data/message.txt
# hello
```

**Lesson:** Confirm the result on screen before taking a screenshot.

</details>

<details>
<summary><b>❌ Error 9: Placeholder <code>CONTAINER_NAME</code> errors in the Task 6 screenshot</summary>

**Where:** Task 6, while checking dependent containers.

**Cause:** I copied the placeholder from the lab instructions and ran it literally. Docker answered `No such container: CONTAINER_NAME`.

**Solution:** Replace the placeholder with a real name, or skip the step if the check returns no containers. In my case, the dependency check returned an empty list, so no stop or remove was needed:
```bash
docker ps -a --filter volume=shared-data
```

**Lesson:** A placeholder in a command must be replaced before running it.

</details>

<details>
<summary><b>❌ Error 10: <code>No such volume</code> while checking <code>shared-data</code></summary>

**Where:** Task 6, after the volume had already been removed.

**Cause:** The error appeared because I checked for the volume after deleting it.

**Solution:** This is expected. Use `docker volume ls` to confirm which volumes exist before and after removal.

**Lesson:** Check the state before changing it, and check again afterwards to confirm the change.

</details>

---

## 💡 Key Takeaways

- **Data lives outside the container.** Volumes, bind mounts, and named volumes all keep data alive when containers are stopped, removed, or replaced.
- **Choose the right storage type.** Use anonymous volumes for throwaway data, named volumes for data you want to find later (like a database), and bind mounts when the host must read the files directly.
- **Read the prompt.** `root@...:/#` and `user@ubuntu:~$` look similar but mean different things. Most of my mistakes came from running a command in the wrong place.
- **Inspect before you delete.** `docker volume inspect`, `docker ps -a --filter volume=`, and `docker volume ls --filter dangling=true` told me what was safe to remove.
- **Rename instead of delete when unsure.** This saved the Lab 8 MongoDB data.
- **Verify, don't assume.** Running `cat` on the Dockerfile and reading the command output before taking screenshots caught problems early.

### Security notes
- The lab's MongoDB runs **without authentication** and publishes port 27017 to the host. Keep this port closed to the internet.
- `--privileged` was given in the lab for Tasks 2 and 3, but these tasks do not need it. I would not use it outside the lab.
- Remove the `-p 27017:27017` option, or stop the container, once the lab is complete.

---

## 📁 Folder Structure

```
Labs/Lab09/
├── README.md                    ← this file
├── Lab9_Solution.pdf            ← full solution report with captions
├── task1/
│   └── Dockerfile               ← Task 1 Dockerfile
└── screenshots/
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

**Lab 09 completed · Kiran Siddique (2023-BCS-052) · DevOps CS-649**

</div>
