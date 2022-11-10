# Docker Swarm Setup

**What is docker swarm?**

A Docker Swarm is a group of either physical or virtual machines that are running the Docker application and that has been configured to join together in a cluster. Docker swarm is a container orchestration tool, meaning that it allows the user to manage multiple containers deployed across multiple host machines.

**[Know More](https://docs.docker.com/engine/swarm/) About `Docker Swarm`**

* Run all the command one by one top of your terminal
* Change `docker.example.com` with your domain name which you have already zoned 

```
export USE_HOSTNAME=docker.example.com
echo $USE_HOSTNAME > /etc/hostname
hostname -F /etc/hostname
apt update && apt upgrade -y
apt install curl
curl -fsSL get.docker.com -o get-docker.sh
CHANNEL=stable sh get-docker.sh
rm get-docker.sh
docker swarm init
docker ps
sudo groupadd docker
sudo usermod -aG docker $USER
```