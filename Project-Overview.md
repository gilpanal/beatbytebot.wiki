The following repository is independent and can be fully run at localhost. 
Two requirements are mandatory in order to set it up properly:
1. Firebase Database
2. Telegram Bot Token

The code structure is as follows:

- Bot code based on Telegraf.js to process messages: [bot.js](https://github.com/gilpanal/bunchofsongs_bot/blob/master/bot.js), [bot_helper.js](https://github.com/gilpanal/bunchofsongs_bot/blob/master/bot_helpers.js)
- DB handler to delegate Firebase library the database operations: [dbhandler](https://github.com/gilpanal/bunchofsongs_bot/tree/master/dbhandler)
- WebDevServer to visually check some of the bot actions: [webdevserver](https://github.com/gilpanal/bunchofsongs_bot/tree/master/webdevserver)