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

### Run Testings

```
$ make test
```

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
