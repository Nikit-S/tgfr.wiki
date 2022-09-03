TGFR — screen-block oriented telegram framework based on [telegram-bot-api](https://github.com/go-telegram-bot-api/telegram-bot-api). It allows faster bot construction.

## Where to start
### Bot
Bot — main object to rule them all. It operates using telegram-bot-api. It performs mainloop that redirects all tgbotapi.Updates based on user id to corresponding user.Chan for blocks to receive them.
### Screen
Is an object to store blocks. Main purpose of this block is sequential execution of blocks stored in internal array. It doesn't know about previous or next screen. It controls user.onElement and performs block.Execute().
### Block
Main object that regulates behavior of the bot and user state. It works by implementing Execute method which is pretty flexible as it receives bot and user objects. Every block is isolated from one another and cant normally pass info between blocks. For this reasons storage is implemented. For more read blocks documentation. For description of blocks read the comments above methods.
### User