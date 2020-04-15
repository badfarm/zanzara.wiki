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