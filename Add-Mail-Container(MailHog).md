## infrastructure/docker-compose.yml

```yml
services:
  mail:
    image: mailhog/mailhog
    ports:
      - 8025:8025
```

## Laravel's .env

`backend/.env`

```
MAIL_HOST=mail
MAIL_PORT=1025
```

## Send Test Mail

```
$ make tinker
Mail::raw('test mail',function($message){$message->to('test@example.com')->subject('test');});
```

http://localhost:8025
