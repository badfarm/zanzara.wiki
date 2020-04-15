You interact with Telegram Api either through the ```Context``` object or the ```Telegram``` object provided by
```$bot->getTelegram()```.

Since Zanzara is based on [ReactPHP]() the http requests are made with an asynchronous [http client]().

Each method returns a ```PromiseInterface```. In case of success the promise returns the object declared as return type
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