## Overview
Here you can learn ho to setup a bot under 30 seconds.
You have 4 simple steps, after that the bot will be able to start and connect to Discord servers

<br>

## Step 0 : Create your bot on the Discord Dev Portal
Resources :

- [Discord Dev Portal](https://discord.com/developers/applications)
- [Youtube video about the dev portal](https://youtu.be/zrNloK9b1ro)

<br>

## Step 1 : Setup the ENV variables
> This framework require one env variable in order to work<br>You can use [dotenv](https://github.com/motdotla/dotenv) or set them up by hand

Env var :
- `DISCORD_BOT_TOKEN` // Your bot Token on the discord dev portal
- `DISCORD_BOT_DEV` // Optional, this trigger the debug logging system. Only `true` or `1` enable it, like the `dim` CLI
<details>
  <summary>version 3.2.0 and older</summary>

  - `DISCORD_BOT_DEV` enables the debug logging system as soon as it is defined, even with `false` or `0`
</details>
<details>
  <summary>version 2.1.2 and older</summary>

  - `DISCORD_BOT_CLIENTID` // is required too, you can also find it on the dev portal
  - `DISCORD_BOT_DEV` // This do exist, but have no impact on anything :/
</details>

<br>

## Step 2 : Create the Discord client
> Only Choose the IntentBits you want<br>This should be trivial since there is nothing new here
```ts
// client.ts
import { Client, GatewayIntentBits, Partials} from 'discord.js';

export const client = new Client({ intents: [
        GatewayIntentBits.Guilds,
        GatewayIntentBits.GuildMembers,
        GatewayIntentBits.GuildMessages,
        GatewayIntentBits.MessageContent,
        GatewayIntentBits.GuildMessageReactions,
        GatewayIntentBits.DirectMessageReactions,
        GatewayIntentBits.DirectMessages
    ],
    partials: [Partials.Channel]
});
```


<br>

## Step 3 : Initialize your bot

<details>
  <summary>Without anything fancy</summary>

```ts
// index.ts
import client from "./client"
import {Bot} from "@spatulox/simplediscordbot"

async function main() {
    const bot = new Bot(client);  // This handle the login process

    bot.client.on(Events.ClientReady, async () => {
        Bot.setRandomActivity(randomActivityList, Time.minute.MIN_10.toMilliseconds())
    })
}
main()
```
Yep, that's it... you can now use the events handler as you wish

</details>



<details>
  <summary>With fancy things </summary>

```ts
// index.ts
import dotenv from "dotenv";
import client from "./client"
import {Bot} from "@spatulox/simplediscordbot"

dotenv.config(); // Here we using dotenv to inject env variable defined in the .env file
async function main() {

    const config: BotConfig = { // config is optionnal, but it trigger some cool stuff
        defaultSimpleColor: SimpleColor.blue, // optional, Used in some Managers (Embed & Components)
        log: {
            info: {channelId: "1162047096220827831", console: true, discord: true},
            error: {channelId: "1162047096220827831", console: true, discord: true},
            warn: {channelId: "1162047096220827831", console: true, discord: true},
            debug: {channelId: "1162047096220827831", console: true, discord: false},
        } // optional,
    }

    const bot = new Bot(client, config); // This handle the login process

    // You can use the instance of "Bot()"
    bot.client.on(Events.ClientReady, async () => {
        Bot.setRandomActivity(randomActivityList, Time.minute.MIN_10.toMilliseconds())
    })

    // You can also use the static access of the client from the Bot class
    Bot.client.on(Events.ClientReady, async () => {
        Bot.setRandomActivity(randomActivityList, Time.minute.MIN_10.toMilliseconds())
    })

    // Or directly the client itself, imported from the client.ts file
    client.on(Events.InteractionCreate, async (interaction) => {
        if(interaction.isChatInputCommand()){
            console.log(interaction);
        }
    })

    // The login is asynchronous : bot.started resolves to true once logged in, false if it failed
    if (!await bot.started) {
        process.exit(1)
    }
}
main()
```

The bot name used in the footers (embeds, components) and as the default modal title is not configured : it is read from the Discord account once the client is ready, and available with `Bot.botName` (`""` before the ready).

<details>
  <summary>version 4.0.2 and older</summary>

  ```ts
  const config: BotConfig = {
        defaultSimpleColor: ...
        botName: "TestBot" // optionnal
        log: ...
  }
  ```

- The bot name was set by hand with `BotConfig.botName`, the embed footer was only added when it was set

</details>

</details>

<br>

## Bot activity

```ts
Bot.setActivity(message: string, type: ActivityType)
Bot.setRandomActivity(randomActivity: RandomBotActivity, intervalMs?: number | null)
Bot.stopRandomActivity()
```
- `setActivity()` sets the activity once.
- `setRandomActivity()` picks a random activity from the list, then a new one every `intervalMs` if given. Calling it again replaces the previous rotation.
- `stopRandomActivity()` stops the rotation, the current activity is kept.

```ts
const randomActivityList: RandomBotActivity = [
    {type: ActivityType.Playing, message: "a normal game"},
    {type: ActivityType.Watching, message: "the logs"},
]
Bot.setRandomActivity(randomActivityList, Time.minute.MIN_10.toMilliseconds())
```

<details>
  <summary>version 3.2.0 and older</summary>

- Calling `setRandomActivity()` twice stacks two rotations, and there is no `stopRandomActivity()`
- `bot.started` doesn't exist

</details>