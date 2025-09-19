# Installation Guide

Welcome to the installation guide for **Adam: a Robot therapist for autistic children**! 

This document provides step-by-step instructions for installing and setting up Adam on **Linux Ubuntu** OS. 

Follow the guide below to get started quickly.

If you encounter problems in the installation, please firstly read the [Troubleshooting](https://github.com/cybernetic-m/LLM-autism-therapist/wiki/Installation#troubleshooting) section, otherwise report an issue on GitHub:  
[Submit an Issue](https://github.com/cybernetic-m/LLM-autism-therapist/issues).

---

## Table of Contents
1. [Operating System](#OS)
2. [Conda Installation](#Conda)
3. [Docker Installation](#Docker)
4. [Docker-Compose Installation](#Docker-Compose)
5. [Choregraphe-NAOqi](#Choregraphe-NAOqi)
6. [Dependencies](#Dependencies)
7. [Groq](#Groq)

---

## OS

Before installing Adam, ensure your system meets the following requirements:

### System Requirements
- **Operating System**:   
  - Ubuntu 24.04 or higher

If you do not have Ubuntu OS, please install it following instructions on [Ubuntu Website](https://ubuntu.com/download/desktop).

## Conda
If you do not have conda installed, we suggest you to install following these steps:

- Download the Miniconda Installer:
```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```

- Run the installer:
```bash
bash Miniconda3-latest-Linux-x86_64.sh
```

- Initialize conda:
```bash
~/miniconda3/bin/conda init 
```

- Apply changes:
```bash
source ~/.bashrc
```

- Verify installation:
```bash
conda --version
```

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
To visualize the Pepper robot you need to install NAOqi and Choregraphe. Follow these instructions to build all the software components 
from a **hri_software** repository.

- Create the **playground** directory (it is the directory where you will cloning Adam software):
```bash
mkdir -p $HOME/playground
```

- Clone the HRI software repository:
```bash
cd $HOME/playground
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
 
- Go inside the docker directory:
```bash
cd $HOME/playground/hri_software/docker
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
---
### Navigating in tmux session
After attaching to the `tmux` session, you will notice a **green bar** at the bottom of the terminal screen. This bar displays several terminal tabs, such as:
- `0:naoqi`
- `1:choregraphe`
- `2:pepper_tools`
- `3:modim`
- `4:playground`

#### Switching Between Terminals
To move between the terminals in `tmux`, you can follows one of these two possibilities:
1. Use the following key combination:
   - Press **`Ctrl + b`** to activate the `tmux` prefix.
   - Then press the corresponding terminal number (e.g., `0`, `1`, or `4`, example => **`Ctrl + b`**, then `0`.) 
2. Click simply with the mouse on the green bar in the part of the terminal that you want to open (example if you click with the mouse on "0:naoqi" will open naoqi terminal)
---

#### Run NAOqi and Choregraphe

- Run NAOqi: 
  - **`Ctrl + b`**, , then `0`
  - Press **`Enter`**

- Run Choregraphe (if this give error, see [Troubleshooting](#Troubleshooting): 
  - **`Ctrl + b`**, , then `1`
  - Press **`Enter`**

- You need for the first time to insert a validation key for Choregraphe when the application is opened, insert this key:
```bash
654e-4564-153c-6518-2f44-7562-206e-4c60-5f47-5f45
```

- Finally inside the tmux session (whatever) you need two install one dependency:

```bash
pip install requests
```

## Dependencies
To manage the dependencies we suggest you to use conda environment. You need to open a new PC terminal session (no tmux!):

- Change directory to playground:
```bash
cd $HOME/playground
```

- Clone the repository inside the playground directory:
```bash
git clone "https://github.com/cybernetic-m/LLM-autistic-therapist.git"
```

- Create the conda environment:
```bash
conda create -n adam python=3.10
```

- Activate the conda environment:
```bash
conda activate adam
```

- Install pip inside the conda environment:
```bash
conda install pip
```

- Install python dependencies:
```bash
pip install -r requirements.txt
```

- Install camera and microphone libraries:
```bash
conda install -c conda-forge qtwayland portaudio pulseaudio 
```

- Install others:
```bash
sudo apt-get install build-essential python3-tk
```

## Groq
In order to use LLMs you need to create a Groq account and a Groq API key. To do so:

- Create a Groq account in the official [website](https://console.groq.com/home).

- On the top right part click on "API key", then put a random name and "copy" the API key created

- Change the directory:

```bash
cd $HOME/playground/LLM-autism-therapist
```

- Create a file "api_key.txt" and run this command, in which instead of "<your_api_key>" put the previous copied key:

```bash
echo <your_api_key> > llm/api_key.txt
```
# Troubleshooting

## Common Issues and Fixes

1. **Choregraphe do not run**:  
If when you run Choregraphe with tmux you have an error like:

```bash
Authorization required ...
QXcbConnection: Could not connect to display :0
...
```

Then open a new terminal (not on tmux session, but on you pc session), and run:
```bash
xhost +local:docker
```

2. **SSL certificate error**:
If you encounter an SSL certificate error:

```bash
sudo apt-get update
```

```bash
sudo apt-get install --reinstall ca-certificates
```

```bash
export SSL_CERT_FILE=$(python -c "import certifi; print(certifi.where())")
```

3. **Microphone recording do not work**:
```bash
pulseaudio -k
```
```bash
pulseaudio --start
```
```bash
sudo alsactl init
```
```bash
sudo modprobe -r snd_hda_intel
```
```bash
sudo modprobe snd_hda_intel
```

4. **Display of the window do not work**:
```bash
export QT_QPA_PLATFORM=xcb
```

If you have additional problems, report an issue on GitHub:  
[Submit an Issue](https://github.com/cybernetic-m/LLM-autism-therapist/issues).

---

### Happy fun with Adam! 🚀

