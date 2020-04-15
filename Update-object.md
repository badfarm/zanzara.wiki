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