## Mailpit

- https://github.com/axllent/mailpit

## Send mail testing

```
$ docker compose exec app php artisan tinker
Mail::raw('test mail',function($message){$message->to('test@example.com')->subject('test');});
```

## Maipit mailbox

http://localhost:8025

<img width="1084" alt="ScreenShot 2023-06-03 22 56 26" src="https://github.com/ucan-lab/docker-laravel/assets/35098175/cdb026aa-6917-4fce-a492-3bd32e8fc7e1">

<img width="1084" alt="ScreenShot 2023-06-03 22 56 29" src="https://github.com/ucan-lab/docker-laravel/assets/35098175/b603f56e-1ddd-4de3-902e-ce14fa28a737">
