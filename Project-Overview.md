To understand the fully scope of this project you would also need to check out:

- https://github.com/gilpanal/bunchofsongs_bot

- https://github.com/gilpanal/bunchofsongs_api

The purpose of the three components is to create an ecosystem for musicians and other people interested in audio to share their work in a free way, bringing the power of bots and real time communication, the ease and universal integration of an API for any client and the accessibility and grateful experience of a cross-platform Web App.

Architecture

![Architecture Diagram Audio Data Flow](https://raw.githubusercontent.com/gilpanal/bunchofsongs_api/master/doc/architecture.png)

Bot

The bot repository is independent and can be fully run at localhost. 
Two requirements are mandatory in order to set it up properly:
1. Firebase Database
2. Telegram Bot Token

The code structure is as follows:

- Bot code based on Telegraf.js to process messages: [bot.js](https://github.com/gilpanal/bunchofsongs_bot/blob/master/bot.js), [bot_helper.js](https://github.com/gilpanal/bunchofsongs_bot/blob/master/bot_helpers.js)
- DB handler to delegate Firebase library the database operations: [dbhandler](https://github.com/gilpanal/bunchofsongs_bot/tree/master/dbhandler)
- WebDevServer to visually check some of the bot actions: [webdevserver](https://github.com/gilpanal/bunchofsongs_bot/tree/master/webdevserver)