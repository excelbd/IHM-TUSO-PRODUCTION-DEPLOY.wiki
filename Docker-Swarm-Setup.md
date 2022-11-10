# Docker Swarm Setup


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