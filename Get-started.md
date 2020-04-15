You process Telegram updates by defining callbacks that reply to a specific update type. Your callback must always
accept one parameter of type ```Context```. The context contains both the ```Update``` received from Telegram and the methods
that allow you to interact with the ```Telegram Api```. In the following example we reply to a _/start_ command by sending a welcome
message using the username retrieved from the update object:
```php
<?php

$bot = new Zanzara($_ENV['BOT_KEY']);

$bot->onCommand('start', function (Context $ctx) {
    $username = $ctx->getMessage()->getFrom()->getUsername();
    $chatId = $ctx->getMessage()->getChat()->getId();

    $ctx->sendMessage($chatId, "Hello $username");
});
```
Further info on [Update object](https://github.com/bohzio/zanzara/wiki/Update-object).

Further info on [Update listeners](https://github.com/bohzio/zanzara/wiki/Update-listeners).

Further info on [Telegram Api methods](https://github.com/bohzio/zanzara/wiki/Telegram-Api-methods).