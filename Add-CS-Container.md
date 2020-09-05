## PHP CS Fixer (PHP Coding Standards Fixer)

https://github.com/FriendsOfPHP/PHP-CS-Fixer

## Edit docker-compose.yml

```yml:docker-compose.yml
services:
  cs:
    image: herloct/php-cs-fixer
    volumes:
      - ./backend:/project
```

## Run php-cs-fixer

```shell-session
# dry run php-cs-fixer
$ docker-compose run cs fix --dry-run -v --diff --diff-format udiff .

# run php-cs-fixer
$ docker-compose run cs fix -v --diff --diff-format udiff .
```

## Add cs command to Makefile

```Makefile
dry-cs:
	docker-compose run cs fix --dry-run -v --diff --diff-format udiff .
fix-cs:
	docker-compose run cs fix -v --diff --diff-format udiff .
```

## Run make cs command

```shell-session
$ make dry-cs
$ make fix-cs
```
