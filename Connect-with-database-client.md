## Connect information

https://github.com/ucan-lab/docker-laravel/blob/master/infrastructure/docker/mysql/Dockerfile#L4-L7

- DB_NAME: `laravel_local`
- DB_USER: `phper`
- DB_PASS: `secret`

## PhpStorm

https://www.jetbrains.com/phpstorm

<img width="800" alt="db-phpstorm" src="https://user-images.githubusercontent.com/35098175/92193030-4ea88100-eea2-11ea-94d5-2991bbd90068.png">

## TablePlus

https://tableplus.com

<img width="500" alt="db-tableplus" src="https://user-images.githubusercontent.com/35098175/92193036-51a37180-eea2-11ea-8e5e-d0dc0c6d6e73.png">

## CLI

```
$ make mysql
```

or

```
$ docker-compose exec db bash
$ mysql -u $MYSQL_USER -p$MYSQL_PASSWORD $MYSQL_DATABASE
```
