- Delete message update event is not available: https://core.telegram.org/bots/api#getting-updates. That's the reason why to remove a file using the bot, it's required to edit the original message by adding a caption which says "delete". See: 
· https://github.com/gilpanal/bunchofsongs_bot/blob/41cbe9411a31ef95d3d83897a1a495c84097d85f/bot.js#L63
· https://github.com/gilpanal/bunchofsongs_bot/blob/41cbe9411a31ef95d3d83897a1a495c84097d85f/bot.js#L82

- There's no way to access file without exposing the bot token: https://stackoverflow.com/questions/60397752/telegram-bot-api-public-download-urls-for-files-contain-bot-token