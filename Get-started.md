First install Zanzara with composer:
```
composer require bohzio/zanzara
```
### Zanzara class
To begin you need to create an instance of ```Zanzara``` class. Zanzara's constructor takes 5 parameters:
* _Required_ ```string $token``` Your bot's token. We strongly encourage you to put your token in an external configuration file and import it with [dotenv](https://github.com/vlucas/phpdotenv) libraries.
* _Optional_ ```Config $config``` Instance of the ```Config``` class. Used for example to switch from polling to webhook mode.
* _Optional_ ```LoggerInterface $logger``` Instance of a PSR-3 logger. Even if not required, we strongly encourage you to provide it in order to trace application errors.
* _Optional_ ```ContainerInterface $container``` Instance of a PSR-7 container. If not provided, Zanzara will use its own container implementation.
* _Optional_ ```LoopInterface $loop``` Instance of the [ReactPHP](https://reactphp.org/) loop. If not provided Zanzara will take care of the loop instantiation.

Here a minimal working example:
```php
<?php

require __DIR__ . '/../autoload.php';

$bot = new Zanzara($_ENV['BOT_KEY']);
```

> Note: by default Zanzara starts in polling mode. This should be the way to go for development environment and simpler bots. To set webhook see [Polling or Webhook](https://github.com/bohzio/zanzara/wiki/Polling-or-Webhook).

> Note: if you start Zanzara in polling mode and you have a webhook set, the Framework will complain saying that you must delete your webhook before.

### Update listeners
The next step is to setup **listeners** for Telegram updates.

You can listen for a specific command through the ```onCommand()``` method:
```php
<?php

require __DIR__ . '/../autoload.php';

$bot = new Zanzara($_ENV['BOT_KEY']);

$bot->onCommand('start', function (Context $ctx) {

});
```
For other listeners (callback queries, inline queries, etc.) see [Update listeners](https://github.com/bohzio/zanzara/wiki/Update-listeners).

### The Context object
As you have seen, each listener methods takes a ```callback``` function as parameter. The callback must always
accept one parameter of type ```Context```. The Context contains both the ```Update``` received from Telegram and the methods that allow you to interact with the ```Telegram Api```. Here some examples:
```php
<?php

require __DIR__ . '/../bootstrap.php';

$bot = new Zanzara($_ENV['BOT_KEY']);

$bot->onCommand('start', function (Context $ctx) {
    $userId = $ctx->getMessage()->getFrom()->getId();
    $chatId = $ctx->getEffectiveChat()->getId();

    $ctx->getUserProfilePhotos($userId);
    $ctx->sendMessage($chatId, 'I have just stolen your profile photos!');
});

$bot->onCbQuery(function (Context $ctx) {
    $callbackQuery = $ctx->getCallbackQuery();

    if ($callbackQuery->getData() === '1') {
        $ctx->sendInvoice($ctx->getEffectiveChat()->getId(), '1 Pepperoni Pizza', $_ENV['PROVIDER_TOKEN']);
    }
    $ctx->answerCallbackQuery($callbackQuery->getId());
});
```
For further info see [Update object](https://github.com/bohzio/zanzara/wiki/Update-object) and [Telegram Api methods](https://github.com/bohzio/zanzara/wiki/Telegram-Api-methods).

### Run
After having defined the listeners just run your bot:
```php
$bot->run();
```
> Note: internally the ```run()``` method runs the ReactPHP loop.