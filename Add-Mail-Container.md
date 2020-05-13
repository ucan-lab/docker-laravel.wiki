## infrastructure/docker-compose.yml

```yml
services:
  mail:
    image: mailhog/mailhog
    ports:
      - 8025:8025
```

## infrastructure/docker/php/Dockerfile

```Dockerfile
ENV MAIL_HOST=mail
ENV MAIL_PORT=1025
```
