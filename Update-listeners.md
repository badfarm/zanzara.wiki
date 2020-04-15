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