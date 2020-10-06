## docker-compose.yml

```yaml
version: "3.8"
volumes:
  php-fpm-socket:
  db-store:
  vendor-store: # add
  node_modules-store: # add
services:
  app:
    build: ./infra/docker/php
    volumes:
      - php-fpm-socket:/var/run/php-fpm
      - ./backend:/work/backend
      - vendor-store:/work/backend/vendor # add

  web:
    build: ./infra/docker/nginx
    ports:
      - 80:80
    volumes:
      - php-fpm-socket:/var/run/php-fpm
      - ./backend:/work/backend
      - node_modules-store:/work/backend/node_modules # add

  db:
    build: ./infra/docker/mysql
    ports:
      - 3306:3306
    volumes:
      - db-store:/var/lib/mysql
```

## Speed measurement

### vendor-store no volume

```
$ time composer install
real	2m40.358s
user	0m4.003s
sys	0m8.209s
```

### vendor-store with volume

```
$ time composer install

real	0m8.383s
user	0m1.849s
sys	0m2.526s
```

### node_modules-store no volume

```
$ time npm install

real	2m 35.33s
user	0m 44.96s
sys	0m 19.44s
```

### node_modules-store with volume

```
$ time npm install

real	0m 20.54s
user	0m 19.64s
sys	0m 7.56s
```

## Supplement

You can't benefit from IDE auto-completion, helpers, etc. in exchange for faster speeds.

## Reference

https://stackoverflow.com/questions/30043872/docker-compose-node-modules-not-present-in-a-volume-after-npm-install-succeeds
