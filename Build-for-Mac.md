## A. Create Laravel Project

Build a new Laravel project.

```
$ git clone git@github.com:ucan-lab/docker-laravel.git
$ cd docker-laravel
$ make create-project
$ make install-recommend-packages
```

http://localhost

## B. Clone and Install

It is assumed that Laravel is already installed.

```
$ git clone git@github.com:ucan-lab/docker-laravel.git
$ cd docker-laravel

# Git clone your Laravel project to the docker-laravel/backend directory
$ git clone git@github.com:laravel/laravel.git docker-laravel/backend

$ make init
```

http://localhost
