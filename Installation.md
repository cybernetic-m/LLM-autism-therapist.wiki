# Installation Guide

Welcome to the installation guide for **Adam: a Robot therapist for autistic children**! 

This document provides step-by-step instructions for installing and setting up Adam on **Linux Ubuntu** OS. 

Follow the guide below to get started quickly.


---

## Table of Contents
1. [Prerequisites Installation](#Prerequisites)
2. [Docker Installation](#Docker)
3. [Docker-Compose Installation](#Docker-Compose)
4. [Choregraphe-NAOqi](#Choregraphe-NAOqi)
4. [Dependences](#Dependences)

---

## Prerequisites

Before installing Adam, ensure your system meets the following requirements:

### 1. System Requirements
- **Operating System**:   
  - Ubuntu 24.04 or higher

If you do not have Ubuntu OS, please install it following instructions on [Ubuntu Website](https://ubuntu.com/download/desktop).

## Docker
Make sure you have docker installed. If not follow these instructions to install it:

- Install docker:
```bash
sudo apt install docker.io
```

- Create the docker group:
```bash
sudo groupadd docker
```

- Add your user to the docker group:
```bash
sudo usermod -aG docker $USER
```

- Apply the group changes:
```bash
newgrp docker
```

- Verify the installation:
```bash
docker --version
```

- Test Docker without sudo (must re-login or open a new terminal):
```bash
docker run hello-world
```

After the test you will see in the terminal something like:
```sh
Hello from Docker!
...
```

## Docker-Compose

- Change the working directory:
```bash
cd /usr/local/bin
```

- Download the Docker Compose binary:
```bash
sudo wget https://github.com/docker/compose/releases/download/1.28.5/docker-compose-Linux-x86\_64
```

- Rename the downloaded file:
```bash
sudo mv docker-compose-Linux-x86_64 docker-compose
```

- Make the file executable:
```bash
sudo chmod a+x docker-compose
```

- Verify the installation:
```bash
docker-compose -v
```

---

## Choregraphe-NAOqi
To visualize the Pepper robot  you need to install NAOqi and Choregraphe. Follow these instructions to build all the software components 
from a **hri_software** repository.

- Clone the HRI software repository:
```bash
git clone https://bitbucket.org/iocchi/hri_software.git
```

- Clone the pepper_tools repository:
```bash
mkdir -p $HOME/src/Pepper
cd $HOME/src/Pepper
git clone https://bitbucket.org/mtlazaro/pepper_tools.git
```

- Clone the modim repository:
```bash
mkdir -p $HOME/src/Pepper
cd $HOME/src/Pepper
git clone https://bitbucket.org/mtlazaro/modim.git
```
 
- Create the **playground** directory (it is the directory where you will cloning Adam software):
```bash
mkdir -p $HOME/playground
```

- Go inside the docker directory:
```bash
cd hri_software/docker
```

- Build the project:
```bash
./build.bash
```

- Run the docker container:
```bash
./run.bash
```
You will see something like:
```bash
Starting <container_name> ... done
Attaching to <container_name>
```
You will use in the next passage the <container_name> that you have started!

- On a new terminal, attach to the container **<container-name>** and connect to the active tmux session inside (change <container_name> with your container name):
```bash
sudo docker exec -it <container-name> tmux a
```
### Navigating in tmux session
After attaching to the `tmux` session, you will notice a **green bar** at the bottom of the terminal screen. This bar displays several terminal tabs, such as:
- `0:naoqi`
- `1:choregraphe`
- `2:pepper_tools`
- `3:modim`
- `4:playground`
For the purpose of this guide, we are interested in the following terminals:
- **`0:naoqi`**
- **`1:choregraphe`**
- **`4:playground`**
---
#### Switching Between Terminals
To move between the terminals in `tmux`, follow these steps:
1. Use the following key combination:
   - Press **`Ctrl + b`** to activate the `tmux` prefix.
   - Then press the corresponding terminal number (e.g., `0`, `1`, or `4`).
   
2. Examples:
   - To switch to the **`0:naoqi`** terminal:
     - Press **`Ctrl + b`**, then `0`.
   - To switch to the **`1:choregraphe`** terminal:
     - Press **`Ctrl + b`**, then `1`.
   - To switch to the **`4:playground`** terminal:
     - Press **`Ctrl + b`**, then `4`.

---
Now that you know how to navigate in `tmux`, proceed with the next sections of the guide for detailed instructions on using each terminal.
---

---

## Troubleshooting

### Common Issues and Fixes

1. **'npm install' fails due to permissions**:  
   Ensure you run the command with elevated privileges or use a Node Version Manager like `nvm`.

2. **Node.js version mismatch**:  
   Verify that you’re using the correct version of Node.js:  
   ```bash
   node --version
   ```

3. **Port Conflict**:  
   If the application fails to start due to a port conflict, try starting your app on another port:  
   ```bash
   PORT=4000 npm start
   ```

For a full list of FAQs, visit the [FAQ Page](https://github.com/your-organization/exampleproject/wiki/FAQ).  
If you have additional problems, report an issue on GitHub:  
[Submit an Issue](https://github.com/your-organization/exampleproject/issues).

---

### Happy fun with Adam! 🚀

