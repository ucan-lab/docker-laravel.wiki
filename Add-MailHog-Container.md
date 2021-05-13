## docker-compose.yml

```yml
services:
  mailhog:
    image: mailhog/mailhog
    ports:
      - target: 8025
        published: 8025
        protocol: tcp
        mode: host
```

## Laravel's .env

`backend/.env`

```
MAIL_HOST=mailhog
MAIL_PORT=1025

MAIL_FROM_ADDRESS=info@example.com
```

This is the default value since Laravel v8.5.0.
https://github.com/laravel/laravel/releases/tag/v8.5.0

## Send Test Mail

```
$ make tinker
Mail::raw('test mail',function($message){$message->to('test@example.com')->subject('test');});
```

http://localhost:8025
