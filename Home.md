Welcome to the Impacta-Health wiki!


## Installing dev tools

- **git**
- **docker**
- **docker-compose**

If you are a developer, may need to install Python and/or Node in  order to build an application:<br>
* [python.org](https://www.python.org/downloads/)
* [nodejs.org](https://nodejs.org/en/)

<br>

## Git

Check official documentation [here](https://git-scm.com/book/pt-br/v2/Come%C3%A7ando-Instalando-o-Git)

**Mac OS:**

```bash
brew install git
```

**Ubuntu:**

```bash
sudo apt install git-all
```

<br>

## Docker

**Docker installation guide:**
* [Docker engine](https://docs.docker.com/engine/install/ubuntu/)
* [Docker desktop](https://docs.docker.com/desktop/install/mac-install/)

**Docker installation via Windows (WSL):**
* [How to install WSL](https://docs.microsoft.com/pt-br/windows/wsl/install)

> Note: If you want to use the docker engine, BE SURE DOWNLOAD UBUNTU VERSION 20.04, as currently the docker engine DOES NOT SUPPORT UBUNTU VERSION 22.04 yet. If you use a mac, may need to install docker via desktop mode (check documentation described above).


1. update the apt package

```bash
sudo apt-get update
```

2. install packages to allow `apt` to use a repository over HTTPS:

```bash
sudo apt-get install \
    ca-certificates \
    curl \
    make \
    gnupg \
    lsb-release
```

3. Add Docker’s official GPG key:

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

4. Use the following command to set up the repository:

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

5. Install Docker Engine

```bash
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

6. Configure Docker to start and autostart on boot

```bash
sudo systemctl enable docker.service
sudo systemctl enable containerd.service
```

7. Verify Docker version

```bash
sudo docker version
```

8. Verify that Docker Engine is installed correctly by running the `hello-world`  image.

```bash
sudo docker run hello-word
```

9. Add Docker as a non-root user

```bash
sudo groupadd docker
```

10. Add your user to the `docker` group.

```bash
sudo usermod -aG docker $USER
```

11. Activate the changes to groups:

```bash
newgrp docker
```

12. Verify that you can run `docker` commands without `sudo`.

```bash
docker run hello-world
```

<br>

## Docker Compose

[Documentation](https://docs.docker.com/compose/install/)

Make sure you install the correct supported version from make file configuration, otherwise it won't work
```bash
curl -SL https://github.com/docker/compose/releases/download/v2.20.3/docker-compose-linux-x86_64 -o /usr/local/bin/docker-compose
```
> The following command will download the 1.29.2 release and save the executable file at /usr/local/bin/docker-compose, which will make this software globally accessible as docker-compose

<br>

```bash
sudo chmod +x /usr/local/bin/docker-compose
```
> Set the correct permissions so that the docker-compose command is executable

<br>

```bash
docker-compose --version
```
You’ll see output similar to this:
```bash
Output:
docker-compose version 1.29.2, build 5becea4c
```

<br>

## Cloning The Astro **Project to the local machine**

1. Create a new folder 

```bash
Create a new folder where the project will be stored
```

2. inside this folder by the terminal type the following command:

SSH:

```bash
git clone git@github.com:ctrlplayteam/astro-project.git
```

HTTPS:

```bash
git clone https://github.com/ctrlplayteam/astro-project.git
```

> Make sure you have access to clone the project. If you use the SSH method to clone the project, you will need to create an new key on your  machine, and add it to your GitHub account. [How to generate SSH key](https://docs.github.com/pt/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

3. Access the astro-project folder:

```bash
cd astro-project
```

4. Build project with command:
```bash
make build
```

5. Open new terminal tab e type the command to load migrations:
```bash
make setup
```

6. Load default fixtures 
```bash
make load
```
