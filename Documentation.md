# About project

**DarkTelegram** - this is a library that simplifies working with Telegram bots using the open Telegram Api in the PHP programming language. The library works using WebHook technology, which is one of the technologies supported by Telegram for sending new events to the server.

Before you start, make sure that you have already created a new bot using [**@BotFather**](https://t.me/BotFather) and enabled the WebHook function with the address of your server. It is also important to keep in mind that Telegram will not send notifications to a server that does not use SSL technology to encrypt information transmitted over the HTTP channel.

# Initialization

The library is initialized by creating an instance of the **DarkTelegram** class. The argument should be the bot token that was issued by [**@BotFather**](https://t.me/BotFather).

```php
<?php

require(__DIR__.'/src/autoload.php');

use Darkners\DarkTelegram;

$token = "YOUR-BOT-API-TOKEN"

$bot = new DarkTelegram($token);
```

Then, for the most part, all methods will be called through the **$bot** variable.


# Setting up the bot

The **$bot->init()** method allows you to automatically initialize all variables coming from the Teleram server.

**Available variables:**
* **$user** - a user object containing information about the user who sent the message.
* **$chat** - a chat object that contains data about the chat from which the message came.
* **$message** - message object.

**Usage example:**
```php
$bot->init($user, $chat, $message);
```

**The variables must be arranged strictly in this order!**


# Data processing

The library includes three different data handlers.

## Messages

Processing a simple message. It operates on the principle of "a message has arrived - I will reply with a message". Organized using the following code:

```php
$bot->message(function ($message) {
    // Do Something
});
```

Usually, message processing is located at the end of the entire bot code.

## Commands

Command processing is one of the main components of any bot. Allows you to perform the required function depending on the requested command. A separate block of code is written for each command, for example:

```php
$bot->command('command', function ($bot, $params) {
    // Do Something
});
```

## Callback

The callback of the buttons is used to process the message depending on the selected button. Each button is assigned a specific `data` value, which is then used to separate functions.

```php
$bot->callback('data', function ($bot, $call) {
    $bot->reply('Some Answer');
});
```

# Available methods

## Sending messages

### sendMessage()

The **$bot->SendMessage()** method allows you to send messages to the user by **chat id**.

**Avaiable arguments:**
* **$chat_id** - user chat identificator
* **$message** - message we need to send
* **$parse_mode** _(Optional)_ - the syntax to which we will pass the markup
* **$reply_to_message_id** _(Optional)_ - id of the message we want to reply to
* **$reply_markup** _(Optional)_ - buttons that we need to send along with the message _(InlineKeyMarkup object)_

**Usage example:**
```php
$bot->sendMessage($chat->id, "Hello, User!", reply_to_message_id: $message->id);
```

### reply()

The **$bot->reply()** method allows you to reply to the last sent message (send a message to the same chat from where the previous one came from).

**Avaiable arguments:**
* **$message** - message we need to send
* **$reply_markup** _(Optional)_ - buttons that we need to send along with the message _(InlineKeyMarkup object)_

**Usage example:**
```php
$bot->reply("Hello, User!");
```


## Inline Keyboard Markup

To work with the keyboard, you need to connect the `Darkners\DarkTelegram\Models\InlineKeyboardMarkup` class.

### Creating a keyboard

In order to create a keyboard for the purpose of sending it later, we need to create a new instance of the _InlineKeyboardMarkup_ class. This is done as follows:

```php
$keyboard = new InlineKeyboardMarkup();
```

### Adding buttons to a Keyboard object

```php
$keyboard->add('Button Text', 'data');
```

Buttons are added using the `add()` method of the keyboard class. For example:

```php
$keyboard->add('Message', 'answer_message');
$keyboard->add('Notify', 'answer_notify');
$keyboard->add('Window', 'answer_window');
```

With this code, we add 3 new buttons to the keyboard.

### Generating the keyboard before sending

```php
$keyboard->build(); // Returns JSON object of keyboard buttons
```

The keyboard is generated for subsequent sending using the _build()_ method. Code example:

```php
$bot->sendMessage($bot->chat_id, "Welcome, User!", reply_markup: $keyboard->build());
```

The keyboard that we created earlier will be attached to the message.

# Methods of the Message object

## Edit message

```php
$message->edit('New Text');
```

**Avaiable arguments:**
* **$text** - message we need to send
* **$parse_mode** _(Optional)_ - the syntax to which we will pass the markup
* **$reply_markup** _(Optional)_ - buttons that we need to send along with the message _(InlineKeyMarkup object)_

## Delete message

```php
$message->delete();
```

**Avaiable arguments:**
* _NONE_


# Methods of the Chat object

## Change chat title

> Using this method is not possible in private chats.

```php
$chat->setTitle('title');
```

**Avaiable arguments:**
* **$title** - new chat title we need to save.