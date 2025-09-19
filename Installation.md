# Installation Guide

Welcome to the installation guide for **Adam: a Robot therapist for autistic children**! 

This document provides step-by-step instructions for installing and setting up Adam on **Linux Ubuntu** OS. 

Follow the guide below to get started quickly.


---

## Table of Contents
1. [Prerequisites Installation](#Prerequisites)
2. [Docker Installation](#Docker)
3. [Dependences](#Dependences)


---

## Prerequisites

Before installing Adam, ensure your system meets the following requirements:

### 1. System Requirements
- **Operating System**:   
  - Ubuntu 24.04 or higher

If you do not have Ubuntu OS, please install it following instructions on [Ubuntu Website](https://ubuntu.com/download/desktop).

### 2. Docker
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



## Post-Installation Checks

After completing installation, verify that ExampleProject is working correctly:

1. Check the application version:
   ```bash
   npm run version
   ```

2. Start the application and ensure it runs without errors:
   ```bash
   npm start
   ```

3. Open the application in your browser (if applicable). Most projects have a default localhost address, such as:  
   [http://localhost:3000](http://localhost:3000)

---

## Repository dependences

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

