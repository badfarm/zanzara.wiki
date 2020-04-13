You process Telegram updates by defining callbacks that reply to a specific update type. Your callback must always
accept one parameter of type ```Context```. The context contains both the Update received from Telegram and the methods
that allow you to interact with Telegram Api. In the following example we reply to a _/start_ command by sending a welcome
message using the username retrieved from the update object:
### Test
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

Besides ```onCommand()``` there are other hooks for Telegram updates, you can find the complete list on [Update types](https://github.com/bohzio/zanzara/wiki/Update-types).

Here the complete list of [Telegram Api methods](https://github.com/bohzio/zanzara/wiki/Telegram-Api-methods).