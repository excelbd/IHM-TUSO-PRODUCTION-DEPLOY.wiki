# Portainer Setup

* Run all the command one by one top of your terminal
* Change `portainer.example.com` with your domain name which you have already zoned

```
export DOMAIN=portainer.example.com
export NODE_ID=$(docker info -f '{{.Swarm.NodeID}}')
docker node update --label-add portainer.portainer-data=true $NODE_ID
curl -L dockerswarm.rocks/portainer.yml -o portainer.yml
docker stack deploy -c portainer.yml portainer
docker stack ps portainer
```

# Check the user interface

After some seconds/minutes, Traefik will acquire the HTTPS certificates for the web user interface.

You will be able to securely access the web UI at `https://portainer.example.com` where you shall immediately create your `username` and `password`.

![image](https://user-images.githubusercontent.com/92359442/201044203-3694c89e-51ad-4663-b172-b35f6f585516.png)

