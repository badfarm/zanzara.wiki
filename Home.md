Sections:
* [Why Zanzara?](https://github.com/bohzio/zanzara/wiki#why-zanzara)
* [Get started](https://github.com/bohzio/zanzara/wiki#get-started)
* [Update listeners](https://github.com/bohzio/zanzara/wiki#update-listeners)
* [Update object](https://github.com/bohzio/zanzara/wiki#update-object)
* [Telegram Api methods](https://github.com/bohzio/zanzara/wiki#telegram-api-methods)
* [Middleware](https://github.com/bohzio/zanzara/wiki#middleware)
* [Conversations](https://github.com/bohzio/zanzara/wiki#conversations)
* [Bulk messaging](https://github.com/bohzio/zanzara/wiki#bulk-messaging)
* [Error Handling](https://github.com/bohzio/zanzara/wiki#error-handling)
* [Polling or Webhook](https://github.com/bohzio/zanzara/wiki#polling-or-webhook)
* [FAQ](https://github.com/bohzio/zanzara/wiki#faq)

# Why Zanzara?
There is plenty of PHP libraries which help you write Telegram bots, so why should you use Zanzara?

#### Easy
We (developers) get annoyed easily, so if we are gonna make a Telegram Bot we want a working 
environment set up ```as soon as possible```. Unlike other libraries that require you to configure a database and mess
up with webhooks/https-server/cron-job, you can copy-paste the following snippet and it just works:
```php
<?php

use Zanzara\Zanzara;
use Zanzara\Context;

require __DIR__ . '/../autoload.php';

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$bot->onCommand('start', function (Context $ctx) {
    $ctx->sendMessage('Hello');
});

$bot->run();
```
Thanks to [ReactPHP](https://reactphp.org/), we can have a long-running process that
[pulls](https://core.telegram.org/bots/api#getupdates) updates from Telegram servers.

#### Asynchronous
Your bot interacts with Telegram through http requests, ```a lot of http requests```. Why wait for a message to
be sent before performing a database query? Zanzara provides a way to call every Telegram Api method asynchronously and
get the result with a React promise. For example:
```php
<?php

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$bot->onCommand("start", function (Context $ctx) {
    $ctx->sendMessage('Hello')->then(
        function (Message $message) {
            // success
        },
        function (ErrorResponse $error) {
            // failed
        }
    );
    // ... in the meantime perform some queries on MySql
});

$bot->run();
```
Asynchronous http requests are just one feature that [ReactPHP]() brings to the table. With its event-driven
non-blocking I/O model ReactPHP can drastically boost your bot performance.

#### Middleware chain
Usually web applications delegate operations like authorization and internalization checks to ```middleware```. 
[ExpressJS](https://expressjs.com/en/guide/using-middleware.html) provides it,
[Laravel](https://laravel.com/docs/7.x/middleware) provides it, ```Zanzara``` provides it. Here a simple example:
```php
<?php

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$m = function(Context $ctx, $next) {
    // do something before
    $next($ctx);
    // do something after
};

$bot->onCommand("start", function (Context $ctx) {
    $ctx->sendMessage('Hello');
})->middleware($m);

$bot->run();
```
More on [Middleware](https://github.com/bohzio/zanzara/wiki#middleware) section.

#### No more 429 annoying errors
Have you ever got a ```429``` error from Telegram? It happens when you send ```too many messages``` to one or more
chats. The official Telegram [documentation](https://core.telegram.org/bots/faq#broadcasting-to-users) encourage you to
spread notifications over longer intervals. We do it for you, just use the ```sendBulkMessage``` method:
```php
<?php

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$bot->onCommand("start", function (Context $ctx) {
    $chatIds = []; // ... read users from database
    $ctx->sendBulkMessage($chatIds, 'A new notification for you', ['parse_mode' => 'HTML']);
});

$bot->run();
```
More on [Bulk messaging](https://github.com/bohzio/zanzara/wiki#bulk-messaging) section.

#### Step by step messages (conversations)
More on [Conversations](https://github.com/bohzio/zanzara/wiki#conversations) section.

# Get started
#### What is Zanzara?
Zanzara is a framework to build asynchronous Telegram bots in PHP.
We suppose you're already familiar with [Telegram](https://core.telegram.org/bots) bots, PHP,
[Composer](https://getcomposer.org/) and that you've at least heard of [ReactPHP](https://reactphp.org/).  

#### Requirements
Just make sure to have PHP (>= 7.0) and [Composer](https://getcomposer.org/) installed on your machine.
> We suppose you've already created a Telegram Bot through [@BotFather](https://telegram.me/BotFather) and you have
> a valid bot token. If not, please read the official Telegram
> [documentation](https://core.telegram.org/bots#creating-a-new-bot) before continuing.

#### Installation
You install Zanzara through ```composer``` as follows:
```
composer require bohzio/zanzara
```

#### Zanzara class
First thing to do is to instantiate the Zanzara class (ensure to have included the ```autoload.php``` file):
```php
<?php

require __DIR__ . '/../autoload.php';

$bot = new Zanzara($_ENV['BOT_TOKEN']);
```
Its constructor takes one mandatory parameter: your bot ```token```. We strongly encourage you to put it in an external
```.env``` file and include it through [dotenv](https://github.com/vlucas/phpdotenv) libraries. We will discuss other
parameters along the next sections.
> Note: by default Zanzara starts in [polling](https://core.telegram.org/bots/api#getupdates) mode. This should be the way to go for development environment and
> simpler bots. To use webhook mode see [Polling or Webhook](https://github.com/bohzio/zanzara/wiki#polling-or-webhook).

#### Listen for updates
Next thing to do is to tell the Framework that we want to listen for Telegram updates.  
For example, to listen for the ```/start``` command:
```php
<?php

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$bot->onCommand('start', function (Context $ctx) {

});
```

You can find the complete list of listener methods in [Update listeners](https://github.com/bohzio/zanzara/wiki#update-listeners) section.

#### The Context object
As you have seen, each listener method takes a ```callback``` function as parameter. The callback must always
accept one parameter of type ```Context```. The Context contains both the ```Update``` received from Telegram and the
methods that allow you to interact with the ```Telegram Api```. Here some examples:
```php
<?php

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$bot->onCommand('start', function (Context $ctx) {
    $userId = $ctx->getMessage()->getFrom()->getId();

    $ctx->getUserProfilePhotos($userId);
    $ctx->sendMessage('I have just stolen your profile photos!');
});

$bot->onCbQuery(function (Context $ctx) {
    $callbackQuery = $ctx->getCallbackQuery();

    if ($callbackQuery->getData() === '1') {
        $ctx->sendInvoice('1 Pepperoni Pizza', $_ENV['PROVIDER_TOKEN']);
    }
    $ctx->answerCallbackQuery($callbackQuery->getId());
});
```
For further info see [Update object](https://github.com/bohzio/zanzara/wiki#update-object) and
[Telegram Api methods](https://github.com/bohzio/zanzara/wiki#telegram-api-methods).

#### Run
After having defined the listeners just run your bot:
```php
$bot->run();
```
If everything is ok you should see such a ```Zanzara is listening...``` message.

# Update listeners
Here the listener methods for Telegram updates based on the type:

| Method | Parameters | Description |
| --- | --- | --- |
| onCommand | ```$command```: string<br>```$callback```: callable | Listen for the specified command |
| onText | ```$text```: string<br>```$callback```: callable | Listen for a message with the specified text |
| onMessage | ```$callback```: callable | Listen for a generic message |
| onReplyToMessage | ```$callback```: callable | Listen for a message that is a reply of another message |
| onEditedMessage | ```$callback```: callable | Listen for an edited message |
| onCbQueryText | ```$text```: string<br>```$callback```: callable | Listen for a callback query with the specified message text |
| onCbQuery | ```$callback```: callable | Listen for a generic callback query |
| onShippingQuery | ```$callback```: callable | Listener for a shipping query |
| onPreCheckoutQuery | ```$callback```: callable | Listen for a pre checkout query |
| onConversation | ```$conversationId```: string<br>```$callback```: callable | Listen for a conversation with the specified id. More on [Conversations](https://github.com/bohzio/zanzara/wiki#conversations) section |
| onSuccessfulPayment | ```$callback```: callable | Listen for a successful payment |
| onPassportData | ```$callback```: callable | Listen for a passport data message |
| onInlineQuery | ```$callback```: callable | Listen for an inline query |
| onChosenInlineResult | ```$callback```: callable | Listen for a chosen inline result |
| onChannelPost | ```$callback```: callable | Listen for a channel post |
| onEditedChannelPost | ```$callback```: callable | Listen for an edited channel post |
| onUpdate | ```$callback```: callable | Listen for a generic update |

Methods that take just a callable as parameter can be called more than once and ```every callback``` will be executed.  
Moreover, listener methods are not exclusive, so for example:

```php
<?php

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$bot->onCommand("start", function (Context $ctx) {

});

$bot->onUpdate(function (Context $ctx) {

});

$bot->run();
```
In this case both ```onCommand``` and ```onUpdate``` callbacks will be executed.

# Update object
You access the Update object with ```$ctx->getUpdate()```. To make your code less cumbersome you can use the following 
```Context```'s shortcut methods:

| Method | Return type |
| --- | --- |
| getUpdateId | int |
| getMessage | Zanzara\Telegram\Type\Message |
| getEditedMessage | Zanzara\Telegram\Type\EditedMessage |
| getChannelPost | Zanzara\Telegram\Type\ChannelPost |
| getEditedChannelPost | Zanzara\Telegram\Type\EditedChannelPost |
| getInlineQuery | Zanzara\Telegram\Type\InlineQuery |
| getChosenInlineResult | Zanzara\Telegram\Type\ChosenInlineResult |
| getCallbackQuery | Zanzara\Telegram\Type\CallbackQuery |
| getShippingQuery | Zanzara\Telegram\Type\Shipping\ShippingQuery |
| getPreCheckoutQuery | Zanzara\Telegram\Type\Shipping\PreCheckoutQuery |
| getPoll | Zanzara\Telegram\Type\Poll\Poll |
| getPollAnswer | Zanzara\Telegram\Type\Poll\PollAnswer |
| getEffectiveUser | Zanzara\Telegram\Type\User |
| getEffectiveChat | Zanzara\Telegram\Type\Chat |

> Note: ```$ctx->getEffectiveChat()``` and ```$ctx->getEffectiveUser()``` allow to get user info regardless of the 
> update type. For example if the Update is a ```Message``` the getEffectiveUser() method will return the same value
> of ```$ctx->getMessage()->getFrom()```. If, instead, the Update is a ```CallbackQuery``` the getEffectiveUser() method
> will return the same value of ```$ctx->getCallbackQuery()->getFrom()```.

All Update objects contain PHPDoc with the same info you find on the official 
[Telegram Bot Api](https://core.telegram.org/bots/api#update), so you can avoid to jump between code and website any
time you need info about the api.

# Telegram Api methods
You interact with Telegram Api either through the ```Context``` object or the ```Telegram``` object provided by
```$bot->getTelegram()```.

Since Zanzara is based on [ReactPHP]() the http requests are made with an asynchronous [http client]().

Each method returns a ```PromiseInterface```. On success the promise returns the object declared as return type
of the method, an ```ErrorResponse``` otherwise. Here an example with ```sendMessage()```:
```php
<?php

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$bot->onCommand('start', function (Context $ctx) {
    // doc says: "Use this method to send text messages. On success, the sent @see Message is returned."
    $ctx->sendMessage('Hello')->then(
        function (Message $message) {
            // success
        },
        function (ErrorResponse $error) {
            echo $error->getErrorCode();
            echo $error->getDescription();
        }
    );
});
```
As you have seen we didn't specify a ```chat_id``` when calling ```$ctx->sendMessage('Hello')```. That's because
by default each method that requires a chat_id takes it from the Context's update. If you really want to send a message
to a different chat_id just specify it in the ```$opt``` array param:
```php
<?php

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$bot->onCommand('start', function (Context $ctx) {
    $chatId = // ... read it from wherever
    $ctx->sendMessage('Hello', ['chat_id' => $chatId]);
});
```
Again, each method takes the required parameters followed by a param ```array $opt``` which allows you to specify
optional parameters. Here an example:
```php
<?php

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$bot->onCommand('start', function (Context $ctx) {
    $ctx->sendMessage('Hello', ['reply_markup' => ['force_reply' => true]]);
});
```
#### Parse mode
With Zanzara you can specify a generic ```parse_mode``` that applies to all Telegram Api methods:
```php
<?php

$config = new Config();
$config->setParseMode(Config::PARSE_MODE_HTML);
$bot = new Zanzara($_ENV['BOT_TOKEN'], $config);
```

#### Complete method list:
For the complete method list just check the
[TelegramTrait](https://github.com/bohzio/zanzara/blob/develop/src/Zanzara/Telegram/TelegramTrait.php) class.


# Middleware
Middleware is a core functionality for any application, it allows to perform actions before and after the request
is processed. With Zanzara middleware can be implemented either as ```callable```:
```php
<?php

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$m = function(Context $ctx, $next) {
    // do something before
    $next($ctx);
    // do something after
};

$bot->onCommand("start", function (Context $ctx) {
    $ctx->sendMessage('Hello');
})->middleware($m);

$bot->run();
```
or classes that implement a ```MiddlewareInterface``` which defines a ```handle(Context $ctx, $next)``` method:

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

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$bot->onCommand('start', function (Context $ctx) {

    $ctx->reply('Hello');

})->middleware(new AuthMiddleware());

$bot->run();
```
In the above examples middleware are specific for a listener callback. You can make a middleware generic for every
callback calling the ```middleware()``` method on ```Zanzara``` class:
```php
<?php

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$m = function(Context $ctx, $next) {
    // do something before
    $next($ctx);
    // do something after
};

$bot->middleware($m);
```
Use ```get($key)``` and ```set($key, $value)``` methods of **Context** to share data between middleware.

# Conversations

# Bulk messaging
Telegram doesn't provide a way to send bulk notifications and if you try to send too many messages in a short amount
of time your requests could be rejected with a 429 error code. As
[Telegram](https://core.telegram.org/bots/faq#broadcasting-to-users) suggests, you should spread messages over a longer
interval. ```Zanzara``` takes care of that, just call the ```sendBulkMessage()``` method on the **Context** object:
```php
<?php

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$bot->onCommand("start", function (Context $ctx) {
    $chatIds = []; // ... read users from database
    $ctx->sendBulkMessage($chatIds, 'A new notification for you', ['parse_mode' => 'HTML']);
});

$bot->run();
```
Under the hood Zanzara sends the messages with an interval of ```two seconds``` between them. You can configure the interval
with ```Config``` class:
```php
<?php

$config = new Config();
$config->setBulkMessageInterval(3.5);
$bot = new Zanzara($_ENV['BOT_TOKEN'], $config);
```

# Error Handling
```Zanzara``` makes all the possible to keep your bot running. So if an ```exception``` occurs the framework catches and
logs it without stopping the process. But where are errors logged? Both in console and in your log files. In fact,
we strongly encourage you to provide a ```PSR-3``` Logger implementation to Zanzara's constructor: 
```php
<?php

$logger = // your logger.

$bot = new Zanzara($_ENV['BOT_TOKEN'], new Config(), $logger);

$bot->run();
```
> Note: your logger implementation should be asynchronous in order to avoid blocking filesystem operation. More on
> [ReactPHP](https://github.com/reactphp/reactphp/wiki/Users#logging) official documentation.

# Polling or Webhook
#### Polling
By default Zanzara starts in ```polling``` mode. It is the best choice for development and simpler Telegram bots since
it does not require a web server with https enabled.  

#### Webhook with ReactPHP http server
If you want to switch to ```webhook``` mode you need to setup an http server. ReactPHP comes with a built-in
[http server](https://github.com/reactphp/http). If you would like to use it:
```php
<?php

$config = new Config();
$config->setUpdateMode(Config::REACTPHP_WEBHOOK_MODE);
$config->setServerUri(8080);
$bot = new Zanzara($_ENV['BOT_TOKEN'], $config);

$bot->run();
```
This way you have a http server listening for Telegram updates on ```localhost:8080```. Telegram requires your webhook
to be exposed under ```https``` protocol. To try webhook mode locally you can use something like
[ngrok](https://ngrok.com/) in order to expose your local webserver to the internet. For ```production``` setup we
suggest you to follow [ReactPHP](https://github.com/reactphp/http) and [Telegram](https://core.telegram.org/bots/webhooks)
guides.  
Before you actually start to receive updates you need to [set your bot's webhook](https://github.com/bohzio/zanzara/wiki#set-webhook).

#### Webhook with other http servers
To use Zanzara with other http server, such as Apache or NGINX:
```php
<?php

$config = new Config();
$config->setUpdateMode(Config::WEBHOOK_MODE);
$bot = new Zanzara($_ENV['BOT_TOKEN'], $config);

$bot->run();
```
Again, for ```production``` setup we suggest you to follow [Telegram](https://core.telegram.org/bots/webhooks) guide.  
Before you actually start to receive updates you need to [set your bot's webhook](https://github.com/bohzio/zanzara/wiki#set-webhook).

#### Set webhook
We prepared a snippet to set the webhook. Assuming that you placed your ```hook.php``` script in the root of your
webserver:
```php
<?php

use Zanzara\Telegram\Type\Response\ErrorResponse;
use Zanzara\Zanzara;

require __DIR__ . '/../autoload.php';

$bot = new Zanzara($_ENV['BOT_TOKEN']);
$telegram = $bot->getTelegram();

$telegram->setWebhook('https://mydomain.com/hook.php')->then(
    function ($true) {
        echo 'Webhook set successfully';
    },
    function (ErrorResponse $error) {
        echo $error;
    }
);

$bot->getLoop()->run();
```
As suggested by [Telegram](https://core.telegram.org/bots/api#setwebhook) to make sure your webhook can be called only
by Telegram servers, you can include your bot's token in the webhook url:
```php
$telegram->setWebhook('https://mydomain.com/hook.php/<token>')
```
Zanzara will take care of the token check, just enable it:
```php
<?php

$config = new Config();
$config->setUpdateMode(Config::WEBHOOK_MODE); // or Config::REACTPHP_WEBHOOK_MODE
$config->setWebhookTokenCheck(true);

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$bot->run();
```

# FAQ
#### Where is the ReactPHP loop?
The [ReactPHP](https://reactphp.org/) loop is already managed by the Framework. You don't need to create and run it.
If you really want to access the loop just call the ```$bot->getLoop()``` method.  
