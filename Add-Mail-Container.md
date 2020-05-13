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

### Send Test Mail

```
$ make tinker
Mail::raw('test mail',function($message){$message->to('test@example.com')->subject('test');});
```

http://127.0.0.1:8025
