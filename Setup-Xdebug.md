## Build app container

```
$ echo APP_BUILD_TARGET=development-xdebug > .env
$ docker compose build app
```

## Re generate container

```
$ docker compose down
$ docker compose up -d
```

## Check Xdebug installed

```
$ docker compose exec app php -v
PHP 8.1.7 (cli) (built: Jun 23 2022 07:57:40) (NTS)
Copyright (c) The PHP Group
Zend Engine v4.1.7, Copyright (c) Zend Technologies
    
    with Xdebug v3.1.5, Copyright (c) 2002-2022, by Derick Rethans
```

```
$ docker compose exec app php artisan -V
Laravel Framework 9.19.0
```

## PhpStorm Settings

### Preferences > PHP

Add CLI Interpreter

<img width="824" alt="ScreenShot 2022-07-05 21 39 42" src="https://user-images.githubusercontent.com/35098175/177355219-0c3a7597-952d-4437-b2b8-600e2122da46.png">

<img width="1065" alt="ScreenShot 2022-07-05 21 39 47" src="https://user-images.githubusercontent.com/35098175/177355311-020837c2-7c0c-4964-b466-a9c8e24ed68f.png">

### Preferences > PHP > Servers > +

<img width="1028" alt="ScreenShot 2022-07-05 21 42 30" src="https://user-images.githubusercontent.com/35098175/177355500-638f3d4e-0374-4641-99f0-306d3042a2b9.png">

Name: docker-laravel
Host: localhost
Port: 9003
Debugger: XDebug
Use path mappings: ✅

### Run > Edit Configrations...

<img width="694" alt="ScreenShot 2022-07-05 21 54 10" src="https://user-images.githubusercontent.com/35098175/177355626-a3d00e12-e296-4743-8ef8-9d5b5612fa3a.png">

<img width="1040" alt="ScreenShot 2022-07-05 21 44 49" src="https://user-images.githubusercontent.com/35098175/177355798-0687e330-6158-4b25-b542-1d6a002204f1.png">

Name: docker-laravel
Filter debug connection by IDE key: ✅
Server: docker-laravel
IDE key: PHPSTORM

### Install Browser toolbar or bookmarklets

https://www.jetbrains.com/help/phpstorm/2022.1/browser-debugging-extensions.html?utm_source=product&utm_medium=link&utm_campaign=PS&utm_content=2022.1
