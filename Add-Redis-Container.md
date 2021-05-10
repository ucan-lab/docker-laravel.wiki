## infrastructure/docker-compose.yml

```yml
volumes:
  redis-store:

services:
  redis:
    image: redis:6.2-alpine
    volumes:
      - redis-store:/data
      - type: volume
        source: redis-store
        target: /data
        volume:
          nocopy: true
```

## infrastructure/docker/php/Dockerfile

```Dockerfile
RUN git clone https://github.com/phpredis/phpredis.git /usr/src/php/ext/redis
RUN docker-php-ext-install redis
```

## Laravel's .env

```
REDIS_HOST=redis
CACHE_DRIVER=redis
SESSION_DRIVER=redis
QUEUE_DRIVER=redis
```

## Redis for Laravel

```
$ make tinker
use Illuminate\Support\Facades\Redis;
Redis::set('name', 'hoge');
Redis::get('name');
```

## Redis cli

```
$ docker-compose exec redis redis-cli

> flushall
OK

> set name "hoge"
OK
> get name
"hoge"
```
