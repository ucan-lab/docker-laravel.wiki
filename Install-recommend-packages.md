```
$ docker compose exec app bash

$ composer require doctrine/dbal
$ composer require --dev ucan-lab/laravel-dacapo
$ composer require --dev barryvdh/laravel-ide-helper
$ composer require --dev beyondcode/laravel-dump-server
$ composer require --dev barryvdh/laravel-debugbar
$ composer require --dev roave/security-advisories:dev-master
$ php artisan vendor:publish --provider="BeyondCode\DumpServer\DumpServerServiceProvider"
$ php artisan vendor:publish --provider="Barryvdh\Debugbar\ServiceProvider"
```
