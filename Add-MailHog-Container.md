## docker-compose.yml

```yml
services:
  app:
    environment:
      - APP_DEBUG=${APP_DEBUG:-true}
      - MAIL_HOST=${MAIL_HOST:-mailhog}
      - MAIL_PORT=${MAIL_PORT:-1025}
      - MAIL_FROM_ADDRESS=${MAIL_FROM_ADDRESS:-info@example.com}

  mailhog:
    image: mailhog/mailhog
    ports:
      - target: 8025
        published: ${MAILHOG_PUBLISHED_PORT:-8025}
        protocol: tcp
        mode: host
```

## Build & Up

```
$ docker compose down
$ docker compose up -d
```

## Send Test Mail

```
$ docker compose exec app php artisan tinker
Mail::raw('test mail',function($message){$message->to('test@example.com')->subject('test');});
```

http://localhost:8025
