## A. Create Laravel Project

Build a new Laravel project.

```
$ git clone git@github.com:ucan-lab/docker-laravel.git
$ cd docker-laravel
$ make create-project
$ make install-development-packages
```

http://127.0.0.1

## B. Clone and Install

It is assumed that Laravel is already installed.

```
$ git clone git@github.com:ucan-lab/docker-laravel.git
$ cd docker-laravel/infrastructure
$ make init
```

http://127.0.0.1

## Tips

### Enter the container

```
$ make app
$ make web
$ make db
```

### Run Migration

```
$ make migrate
```

### Running Testings

```
$ make test
```

### Send Test Mail

```
$ make tinker
Mail::raw('test mail',function($message){$message->to('test@example.com')->subject('test');});
```

http://127.0.0.1:8025

### MySQL connection

```
$ make mysql
```

### Node(yarn)

```
$ make yarn
```

### Redis for Laravel

```
$ make tinker
use Illuminate\Support\Facades\Redis;
Redis::set('name', 'hoge');
Redis::get('name');
```

### Redis cli

```
$ docker-compose exec redis redis-cli
```
