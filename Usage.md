# **USAGE**

To run Adam:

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

- Run Choregraphe (if this give error, see [Troubleshooting](#Troubleshooting): 
  - **`Ctrl + b`**, , then `1`
  - Press **`Enter`**

## Run the server file
On a new PC terminal (not tmux!):

- 

```bash
cd
```




