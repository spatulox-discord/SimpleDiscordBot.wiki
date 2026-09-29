## Overview
The `Bot` class provide a simple logger<br>
This logger, can send log message in the console and/or in discord channel, depending on how you configure it.

> See [Starting#step-3 "with fancy things"](https://github.com/spatulox-discord/SimpleDiscordBot/wiki/01-%E2%80%90-Starting#step-3--initialize-your-bot) to initialize the logging system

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
> You can define if the type of logging should show or not inside the console and/or on a Discord channel


<br>

## What is `SendableComponent`
> [See more](https://github.com/spatulox-discord/SimpleDiscordBot/wiki/04-%E2%80%90-Managers#what-is-sendablecomponent)
```ts
// This is a custom type which groups all thing which can be send in a message
// This can be discordjs builders, all type of SelectMenu, and ActionRowBuilder for messages only
export type SendableComponent = EmbedBuilder
    | ContainerBuilder
    | BaseSelectMenuBuilder<any>
    | ActionRowBuilder<MessageActionRowComponentBuilder>;
```
The logging system provide 4 type of log, each one accepting a string, a `SendableComponent` or an array of `SendableComponent` :
- `info(content: string | SendableComponent | SendableComponent[])`
- `warn(content: string | SendableComponent | SendableComponent[])`
- `error(content: string | SendableComponent | SendableComponent[])`
- `debug(content: string | SendableComponent | SendableComponent[])` // Only triggered when `DISCORD_BOT_DEV` is set up (see [Starting](https://github.com/spatulox-discord/SimpleDiscordBot/wiki/01-%E2%80%90-Starting#step-1--setup-the-env-variables))

The current log configuration is available with `Bot.log.config()` (same as `Bot.config.log`).
<details>
  <summary>version 2.1.2 and older</summary>

- `DISCORD_BOT_DEV` have no impact on the `debug(content: string | SendableComponent)` method

</details>

<br>

## Usage

In order to use it, you just have to use the `Bot` class :
```ts
await Bot.log.info("some info")
await Bot.log.warn("some warn")
await Bot.log.error("some error")
await Bot.log.debug("some debug")
```

You can also use [Managers](https://github.com/spatulox-discord/SimpleDiscordBot/wiki/04-%E2%80%90-Managers) for messages
```ts
await Bot.log.info(EmbedManager.success("Things are working !"))
await Bot.log.info(SelectMenuManager.users("users_menu"))
await Bot.log.info(ComponentManager.success("Things are working great !"))
await Bot.log.error([EmbedManager.error("Something failed"), SelectMenuManager.users("users_menu")])
```

## Result in the console
- For string
> - [15/04/2026 - 18:00:03] [INFO] some info
> - [15/04/2026 - 18:00:03] [WARN] some warn
> - [15/04/2026 - 18:00:03] [ERROR] some error
> - [15/04/2026 - 18:00:03] [DEBUG] some debug

- For Embed
> - The description will be print in the console, if the description doesn't exist, the title will be print
> - It is printed at the level of the log (`Bot.log.error(embed)` prints an error), and only when `console` is enabled for that level

- For Container, SelectMenus, ActionRowBuilder & arrays
> - Since this is some weird thing, nothing is print in the console because what can be printed ?

<details>
  <summary>version 3.2.0 and older</summary>

- An embed was always printed as INFO in the console, whatever the level and the `console` option
- Arrays of `SendableComponent` were not accepted

</details>
