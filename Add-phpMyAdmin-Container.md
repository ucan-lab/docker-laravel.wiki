## Edit docker-compose.yml

```
volumes:
  # Append
  pma-session-store:

services:
  # Append
  pma:
    image: phpmyadmin/phpmyadmin:5.0.2
    environment:
      - PMA_HOST=db
      - PMA_USER=root
      - PMA_PASSWORD=secret
    ports:
      - 8080:80
    volumes:
      - pma-session-store:/sessions
```

## Build

```
$ docker-compose up -d
```

## phpMyAdmin

http://127.0.0.1:8080

<img width="1680" alt="ScreenShot 2020-09-22 19 11 42" src="https://user-images.githubusercontent.com/35098175/93873394-9b96af00-fd0c-11ea-931d-66da31ca816d.png">

<img width="1680" alt="ScreenShot 2020-09-22 19 11 46" src="https://user-images.githubusercontent.com/35098175/93873402-9df90900-fd0c-11ea-9ca8-1770b5e3c1fb.png">
