# How To Run Wordpress in Docker
```bash
docker pull mysql

docker pull wordpress

docker run \
    -d \
    -e MYSQL_ROOT_PASSWORD=my-secret-pw \
    --name goal-mysql \
    mysql

docker run \
    -d \
    --link goal-mysql:mysql \
    --name goal-wordpress \
    -p 80:80 \
    -v /home/me/www/html:/var/www/html \
    wordpress
```