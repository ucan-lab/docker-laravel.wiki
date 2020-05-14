## Connect information

https://github.com/ucan-lab/docker-laravel/blob/master/infrastructure/docker/mysql/Dockerfile#L4-L7

- DB_NAME: `laravel_local`
- DB_USER: `phper`
- DB_PASS: `secret`

## PhpStorm

![db-phpstorm.png](https://github.com/ucan-lab/docker-laravel/blob/master/screenshot/db-phpstorm.png)

## TablePlus

![db-tableplus.png](https://github.com/ucan-lab/docker-laravel/blob/master/screenshot/db-tableplus.png)

## CLI

```
$ cd infrastructure
$ make mysql
```

or

```
$ cd infrastructure
$ docker-compose exec db bash
$ mysql -u $MYSQL_USER -p$MYSQL_PASSWORD $MYSQL_DATABASE
```
