# **USAGE**

In this section there are the passages to use Adam for therapy sessions.

## Run NAOqi and Choregraphe

- Go to the docker directory:
```bash
cd $HOME/playground/hri_software/docker
```

- Run the container:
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

- Run NAOqi: 
  - **`Ctrl + b`**, , then `0`
  - Press **`Enter`**

- Run Choregraphe: 
  - **`Ctrl + b`**, , then `1`
  - Press **`Enter`**

## Select Pepper and see the port
Another important passage is selecting the right robot on Choregraphe and see the port.

- Open on Choregraphe the **"Edit/Preferences"** section, then go to **"Virtual Robot"**

- Select "Pepper Y20 (V16)" robot and see on the below part of the window something like 
```bash
"NAOqi state: Running on port <your_port_number>" 
```

## Run the server file
On a new PC terminal (not tmux!):

- Go to the repository directory:

```bash
cd $HOME/playground/LLM-autism-therapist
```

- Run the **"server.py"** file:

```bash
python server/server.py
```

## Run the robot client file
On tmux session, go to the playground directory in this way (or simply clicking with mouse on "4:playground"):

- **`Ctrl + b`**, , then `4`
  - Press **`Enter`**

- Go to the directory where it is placed the file "Robot_Client.py":
```bash
cd LLM-autism-therapist/robot
```

- Run the Robot Client (where <your_port_number> is the number that you have read on Choregraphe in the previous passage):
```bash
python Robot_Client.py -port <your_port_number>
```

## Browser Client
You need to open a Browser Client to use the GUI for the simulation

- Open every browser (e.g. Mozilla Firefox, Google Chrome, Microsoft Edge)

- Write in the search bar
```bash
http://127.0.0.1:5000/
```
You will see the interface for the simulation!