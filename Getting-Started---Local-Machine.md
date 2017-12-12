Install a mongo DB locally. By Default, HAL will look for a mongo database on localhost. 

Run the HAL executable

???

Profit. 

***

To add a telegram bot, register it using the botfather user on telegram.
Then do a 

    POST http://localhost:8000/bot
    BODY: { "Token":"<Your bot token here>"} 

Hal will now use this bot for its interactions. 