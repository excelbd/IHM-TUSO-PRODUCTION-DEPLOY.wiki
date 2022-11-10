# Install OpenSSH Server

* Use Root User
* Run all the command one by one top of your terminal

```
sudo su
apt update && apt upgrade -y
apt install openssh-server
ufw allow ssh
systemctl status ssh
init 6
```