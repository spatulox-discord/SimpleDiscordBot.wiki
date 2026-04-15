## Overview
Here you can learn ho to setup a bot under 30 seconds.
You have simple x steps, after that the bot will be able to start and connect to Discord servers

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
<details>
  <summary>Info for v2.1.2 and older</summary>

  - `DISCORD_BOT_CLIENTID` // is required too, you can also find it on the dev portal
</details>

<br>

## Step 2 : Create the Discord client
> Only Choose the IntentBits you want<br>This should be trivial since there is nothing new here
```ts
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
> 
```ts
```