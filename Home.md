# Documentation
The doc is so organized:
* [Why Zanzara?]()
* [Get started]()
* [Update listeners](todo)
* [Update object](todo)
* [Telegram Api methods](todo)
* [Middleware](todo)
* [Conversations](todo)
* [Bulk messaging](todo)
* [Error Handling](todo)
* [Polling or Webhook](todo)
* [Where is the ReactPHP loop?](todo)
* [Contact us](todo)

## Why Zanzara?
There is plenty of PHP libraries which help you write Telegram bots, so why should you use Zanzara?

#### Easy
We (developers) get annoyed easily, so if we are gonna make a Telegram Bot we want a working 
environment set up ```as soon as possible```. Unlike other libraries that require you to configure a database and mess
up with webhooks/https-server/cron-job, you can copy-paste the following snippet and it just works:
```php
<?php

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

require __DIR__ . '/../autoload.php';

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
More on [Telegram Api methods](todo) section.

#### Middleware
Usually web applications delegate operations like authorization and internalization checks to ```middleware```. 
[ExpressJS](https://expressjs.com/en/guide/using-middleware.html) provides it,
[Laravel](https://laravel.com/docs/7.x/middleware) provides it, ```Zanzara``` provides it. Here a simple example:
```php
<?php

require __DIR__ . '/../autoload.php';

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
More on [Middleware](todo) section.

#### No more 429 annoying errors
Have you ever got a ```429``` error from Telegram? It happens when you send ```too many messages``` to one or more chats. The
official Telegram [documentation](todo) encourage you to spread notifications over longer intervals. We do it for you, just
use ```sendBulkMessage``` method:
```php
<?php

require __DIR__ . '/../autoload.php';

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$bot->onCommand("start", function (Context $ctx) {
    $chatIds = []; // ... read users from database
    $ctx->sendBulkMessage($chatIds, 'A new notification for you', ['parse_mode' => 'HTML']);
});

$bot->run();
```
More on [Bulk messaging](todo) section.

#### Step by step messages (conversations)
More on [Conversations](todo) section.

#### It's built on top of ReactPHP
Last but not least, you can take advantage of all [ReactPHP](https://reactphp.org/) features.

## Get started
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
You install Zanzara through ```Composer``` as follows:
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
> simpler bots. To use webhook mode see [Polling or Webhook](todo).

#### Listen for updates
Next thing to do is to tell the Framework that we want to listen for Telegram updates.  
For example, to listen for the ```/start``` command:
```php
<?php

require __DIR__ . '/../autoload.php';

$bot = new Zanzara($_ENV['BOT_TOKEN']);

$bot->onCommand('start', function (Context $ctx) {

});
```

You can find the complete list of listener methods in [Update listeners](todo) section.

#### The Context object
As you have seen, each listener method takes a ```callback``` function as parameter. The callback must always
accept one parameter of type ```Context```. The Context contains both the ```Update``` received from Telegram and the
methods that allow you to interact with the ```Telegram Api```. Here some examples:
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
For further info see [Update object](todo) and
[Telegram Api methods](todo).

#### Run
After having defined the listeners just run your bot:
```php
$bot->run();
```
If everything is ok you should see such a ```Zanzara is listening...``` message.

## Update listeners
Here the listener methods for Telegram updates based on the type:
* ```$bot->onCommand($command, $callback)``` Replies to a command
* ```$bot->onText($text, $callback)``` Replies to a message based on its text
* ```$bot->onMessage($callback)``` Replies to a generic message
* ```$bot->onReplyToMessage($callback)``` Replies to a message that is a reply of another message
* ```$bot->onEditedMessage($callback)``` Replies to an edited message
* ```$bot->onCbQueryText($text, $callback)``` Replies to a callback query based on the text of the message
* ```$bot->onCbQuery($callback)``` Replies to a generic callback query
* ```$bot->onShippingQuery($callback)``` Replies to a shipping query
* ```$bot->onPreCheckoutQuery($callback)``` Replies to a pre checkout query
* ```$bot->onConversation($callback)```
* ```$bot->onSuccessfulPayment($callback)``` Replies to a successful payment
* ```$bot->onPassportData($callback)``` Replies to a passport data message
* ```$bot->onInlineQuery($callback)``` Replies to an inline query
* ```$bot->onChosenInlineResult($callback)``` Replies to a chosen inline result
* ```$bot->onChannelPost($callback)``` Replies to a channel post
* ```$bot->onEditedChannelPost($callback)``` Replies to an edited channel post
* ```$bot->onUpdate($callback)``` Replies to a generic update

## Update object
You access the Update object with ```$ctx->getUpdate()```. To make your code less cumbersome you can use the following 
```Context```'s shortcut methods:
* ```$ctx->getUpdateId(): int```
* ```$ctx->getMessage(): Message```
* ```$ctx->getEditedMessage(): EditedMessage```
* ```$ctx->getChannelPost(): ChannelPost```
* ```$ctx->getEditedChannelPost(): EditedChannelPost```
* ```$ctx->getInlineQuery(): InlineQuery```
* ```$ctx->getChosenInlineResult(): ChosenInlineResult```
* ```$ctx->getCallbackQuery(): CallbackQuery```
* ```$ctx->getShippingQuery(): ShippingQuery```
* ```$ctx->getPreCheckoutQuery(): PreCheckoutQuery```
* ```$ctx->getPoll(): Poll```
* ```$ctx->getPollAnswer(): PollAnswer```
* ```$ctx->getEffectiveUser(): User```
* ```$ctx->getEffectiveChat(): Chat```

> Note: ```$ctx->getEffectiveChat()``` and ```$ctx->getEffectiveUser()``` allow to get user info regardless of the 
> update type. For example if the Update is a ```Message``` the getEffectiveUser() method will return the same value
> of ```$ctx->getMessage()->getFrom()```. If, instead, the Update is a ```CallbackQuery``` the getEffectiveUser() method
> will return the same value of ```$ctx->getCallbackQuery()->getFrom()```.

All Update objects contain PHPDoc with the same info you find on the official 
[Telegram Bot Api](https://core.telegram.org/bots/api#update), so you can avoid to jump between code and website any
time you need info about the api.

## Telegram Api methods
You interact with Telegram Api either through the ```Context``` object or the ```Telegram``` object provided by
```$bot->getTelegram()```.

Since Zanzara is based on [ReactPHP]() the http requests are made with an asynchronous [http client]().

Each method returns a ```PromiseInterface```. On success the promise returns the object declared as return type
of the method, an ```ErrorResponse``` otherwise. Here an example with ```sendMessage()```:
```php
<?php

$bot = new Zanzara($_ENV['BOT_KEY']);

$bot->onCommand('start', function (Context $ctx) {
    $chatId = $ctx->getEffectiveChat()->getId();

    // doc says: "Use this method to send text messages. On success, the sent Message is returned."
    $ctx->sendMessage($chatId, 'Hello')->then(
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
> Note: each method takes the required parameters followed by a param ```array $opt``` which allows you to specify
> optional parameters.

Here the complete method list:
* ```sendMessage(int $chat_id, string $text, ?array $opt = [])``` Use this method to send text messages. On success, 
the sent Message is returned. More on https://core.telegram.org/bots/api#sendmessage
* ```sendMessage(int $chat_id, string $text, ?array $opt = [])``` Use this method to send text messages. On success, 
the sent Message is returned. More on https://core.telegram.org/bots/api#sendmessage
* ```sendMessage(int $chat_id, string $text, ?array $opt = [])``` Use this method to send text messages. On success, 
the sent Message is returned. More on https://core.telegram.org/bots/api#sendmessage
* ```sendMessage(int $chat_id, string $text, ?array $opt = [])``` Use this method to send text messages. On success, 
the sent Message is returned. More on https://core.telegram.org/bots/api#sendmessage
* ```sendMessage(int $chat_id, string $text, ?array $opt = [])``` Use this method to send text messages. On success, 
the sent Message is returned. More on https://core.telegram.org/bots/api#sendmessage

## Middleware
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

## Conversations

## Bulk messaging

## Error Handling

## Polling or Webhook
By default Zanzara starts in polling mode. It is the best choice for development and simpler Telegram bots since
it does not require a web server with https enabled. You can switch to webhook mode just with one configuration
parameter:

```php
<?php

$config = new Config();
$config->setUpdateMode(Config::WEBHOOK_MODE);
$bot = new Zanzara($_ENV['BOT_KEY'], $config);
```
This way Zanzara will start a ReactPHP [http server](https://github.com/reactphp/http) on port 8080. Of course, before
you effectively start to receive updates you need to set the webhook url. You can set it with this script bla bla

## Where is the ReactPHP loop?

## Contact us