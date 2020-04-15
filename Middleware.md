Middleware is a core functionality for any application, it allows to perform actions before and after the request
is processed. With Zanzara middleware are implemented as classes that implement a ```MiddlewareInterface``` which defines
a ```handle(Context $ctx, $next)``` method. Here an example:

```php
<?php

class AuthMiddleware implements MiddlewareInterface
{

    public function handle(Context $ctx, $next)
    {
        // ... do something before
        $next($ctx);
        // ... do something after
    }

}
```

To use it:

```php
<?php

$bot = new Zanzara($_ENV['BOT_KEY']);

$bot->onCommand('start', function (Context $ctx) {

    $ctx->reply('Hello');

})->middleware(new AuthMiddleware());

$bot->run();
```
Use ```get($key)``` and ```set($key, $value)``` methods of **Context** to share data between middleware.
