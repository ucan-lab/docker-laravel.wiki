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
