Welcome, here you can find the complete documentation about ```Zanzara Framework```.

It is so structured:
* [Get started](https://github.com/bohzio/zanzara/wiki/Documentation#get-started)
* [Update types](https://github.com/bohzio/zanzara/wiki/Documentation#update-types)
* [Telegram Api methods](https://github.com/bohzio/zanzara/wiki/Documentation#telegram-api-methods)
* [Middleware](https://github.com/bohzio/zanzara/wiki/Documentation#middleware)
* [Conversations](https://github.com/bohzio/zanzara/wiki/Documentation#conversations)
* [Error Handling](https://github.com/bohzio/zanzara/wiki/Documentation#error-handling)
* [Polling or Webhook](https://github.com/bohzio/zanzara/wiki/Documentation#polling-or-webhook)

You can navigate with the right sidebar.

### Get started
You process Telegram updates by defining callbacks that reply to a specific update type. Your callback must always
accept one parameter of type ```Context```. The context contains both the Update received from Telegram and the methods
that allow you to interact with Telegram Api. In the following example we reply to a _/start_ command by sending a welcome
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
We retrieved the message through ```$ctx->getMessage()```. You get further info about the update with the following methods:
* ```$ctx->getUpdateId(): int```
* ```$ctx->getMessage(): Message```
* ```$ctx->getEditedMessage(): EditedMessage```
* ```$ctx->getChannelPost():ChannelPost```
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

Besides ```onCommand()``` there are other hooks for Telegram updates, you can find the complete list on [Update types](https://github.com/bohzio/zanzara/wiki/Documentation#update-types).

Here the complete list of [Telegram Api methods](https://github.com/bohzio/zanzara/wiki/Documentation#telegram-api-methods).

### Update types
Here the hook methods for Telegram updates based on the type:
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

### Telegram Api methods
Promise is casted to bla bla

### Middleware
Middleware is a core functionality for any application, it allows to perform actions before and after the request
is processed. With Zanzara middleware are implemented as classes that implement a **MiddlewareInterface** which defines
a **handle(Context $ctx, $next)** method. Here an example:

```php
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

$bot = new Zanzara('token');

$bot->onCommand('start', function (Context $ctx) {

    $ctx->reply('Hello');

})->middleware(new AuthMiddleware());

$bot->run();
```
Use ```get($key)``` and ```set($key, $value)``` methods of **Context** to share data between middleware.

### Conversations
Conversations

### Error Handling
Error Handling

### Polling or Webhook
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