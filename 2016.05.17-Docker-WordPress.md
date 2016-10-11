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

If you run into upload size limits, add a file called `php.ini` in `www/html` like the following:
```ini
[PHP]
; see: http://git.php.net/?p=php-src.git;a=blob_plain;f=php.ini-production;hb=HEAD

; Maximum allowed size for uploaded files.
; http://php.net/upload...­
upload_max_filesize = 20M
```