## Docker
docker run -d --name my-app --restart unless-stopped -p 8080:80 nginx:alpine

## info
docker context show 
docker stats
docker info
docker network ls
docker volume ls
docker system df
docker stats --no-stream
## network
create <net_name>
ls
inspect <net_name>
connect <net_name> <host>
disconnect <net_name> <host>
rm <net_name>
prune #снести все неиспользуемые сети

