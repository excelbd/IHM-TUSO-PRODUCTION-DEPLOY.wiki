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