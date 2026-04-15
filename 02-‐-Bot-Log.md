## Overview
The `Bot` class provide a simple logger

> See [Starting#step-3 "with fancy things"](https://github.com/spatulox-discord/SimpleDiscordBot/wiki/01-%E2%80%90-Starting#step-3--initialize-your-bot) to initialize the logging system

<br>

## What ?

The logging system provide 4 type of log :
- info(str: string)
- warn(str: string)
- error(str: string)
- debug(str: string) // Only triggered when `DISCORD_BOT_DEV` is set up

<br>

## How

You can define where the log are shown when [creating the bot config](https://github.com/spatulox-discord/SimpleDiscordBot/wiki/01-%E2%80%90-Starting#step-3--initialize-your-bot)
```ts
const config: BotConfig = {
    log: {
        info: {channelId: "some_channel_id", console: true, discord: true},
        error: {channelId: "some_channel_id", console: true, discord: true},
        warn: {channelId: "some_channel_id", console: true, discord: true},
        debug: {channelId: "some_channel_id", console: true, discord: false},
    }
}
```
> You can define if the type of loggin should show or not inside the console and/or on a Discord channel

<br>

In order to use it, you juste have to use the `Bot` class :
```ts
Bot.log.info("some info")
Bot.log.warn("some warn")
Bot.log.error("some error")
Bot.log.debug("some debug")
```

The result of the log will be under this format :
> - [15/04/2026 - 18:00:03] [INFO] some info
> - [15/04/2026 - 18:00:03] [WARN] some warn
> - [15/04/2026 - 18:00:03] [ERROR] some error
> - [15/04/2026 - 18:00:03] [DEBUG] some debug
