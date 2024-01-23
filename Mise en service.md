# CAS1 - Mise en service 

> Raw Doc

## Début

Deploy VM Linux Debian 12 - Docker Controller

### Specs

![image-20240123134012028](assets/image-20240123134012028.png)

```
Network Adapter : VM Net 7 (NAT)
Réseau : 10.0.0.0/24 
Gateway : 10.0.0.2
[X] Connect host to virtual adapter
[ ] Use local DHCP
```

```
IP : 10.0.0.100 /24
GW : 10.0.0.2
root -> Pa$$w0rd
cpnv -> Pa$$w0rd
```

```
Softwar Selection
Remove everything exept
[x] SSH Server
[x] Standard system utilities
```

---

```
su root
apt-get update
apt install sudo

sudo usermod -aG sudo cpnv
su cpnv

sudo apt update
```

```
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo docker run hello-world

[Output]
cpnv@cas1-dockerctrl:~$ sudo docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
c1ec31eb5944: Pull complete
Digest: sha256:4bd78111b6914a99dbc560e6a20eab57ff6655aea4a80c50b0c5491968cbc2e6
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

cpnv@cas1-dockerctrl:~$
```

SRC : https://docs.docker.com/engine/install/debian/
