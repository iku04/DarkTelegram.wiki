# Initialization

The library is initialized by creating an instance of the **DarkTelegram** class. The argument should be the bot token that was issued by **@BotFather**.

```php
<?php

require(__DIR__.'/src/autoload.php');

use Darkners\DarkTelegram;

$token = "YOUR-BOT-API-TOKEN"

$bot = new DarkTelegram($token);
```

Then, for the most part, all methods will be called through the **$bot** variable.


# Available methods

## $bot->init()

The **$bot->init()** method allows you to automatically initialize all variables coming from the Teleram server.
### Available variables:
* $user
* $chat
* $message

**The variables must be arranged strictly in this order!**


## $bot->sendMessage()

The **$bot->SendMessage()** method allows you to send messages to the user by **chat id**.

### Avaiable arguments:
* **$chat_id** - user chat identificator
* **$message** - message we need to send
* **$parse_mode** _(Optional)_ - the syntax to which we will pass the markup
* **$reply_to_message_id** _(Optional)_ - id of the message we want to reply to
* **$reply_markup** _(Optional)_ - buttons that we need to send along with the message
