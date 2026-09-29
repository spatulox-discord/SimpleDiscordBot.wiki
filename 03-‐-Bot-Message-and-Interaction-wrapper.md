## Overview
The framework provide a message and an interaction wrapper

## What is `SendableComponent`
> [See more](https://github.com/spatulox-discord/SimpleDiscordBot/wiki/04-%E2%80%90-Managers#what-is-sendablecomponent)
```ts
// This is a custom type which groups all thing which can be send in a message
// This can be discordjs builders, all type of SelectMenu, and ActionRowBuilder for messages only
export type SendableComponent = EmbedBuilder
    | ContainerBuilder
    | BaseSelectMenuBuilder<any>
    | ActionRowBuilder<MessageActionRowComponentBuilder>;

// The type is exported if you need it in your own helpers
import type {SendableComponent} from "@spatulox/simplediscordbot"
```

Every method below also accepts an **array** of `SendableComponent`. When a `ContainerBuilder` (Components V2) is part of the message :
- the `IsComponentsV2` flag is set automatically
- a text `content` is turned into a `TextDisplay` on top of the message, since Discord refuses a content in a Components V2 message
- an `EmbedBuilder` can't be sent with it (Discord refuses embeds in a Components V2 message) : an error is thrown


## Message Wrapper

### Main methods
```ts
Bot.message.send(channel, content) // → for channels (TextChannel, DMChannel, ThreadChannel or channel ID 
Bot.message.sendDM(user, content) // → for users (User, GuildMember or user ID string).
```

Both methods support the same flexible signatures for `content`:

    string (plain text)

    SendableComponent | SendableComponent[] (embeds, selects, rows, containers)

    MessageCreateOptions (full raw Discord.js options)

When `channel` is an ID, the channel is taken from the cache, or fetched if it isn't cached.


### Convenience helpers
```ts
Bot.message.success(channel | user, message: string): Promise<Message | null>;
Bot.message.error(channel | user, message: string): Promise<Message | null>;
```
Send `EmbedManager.success(message)` / `EmbedManager.error(message)`.

<details>
  <summary>version 3.2.0 and older</summary>

- `success()` / `error()` sent the message twice : as the content and inside the embed
- `Bot.message.send(channelId)` only looked in the cache, an uncached channel was considered invalid
- Arrays of `SendableComponent` were not accepted, and a text content + a `ContainerBuilder` was refused by Discord

</details>


### Usage
```ts
// To a text channel
const message = await Bot.message.send(
    channel,
    "Hello world!"
);

const message = await Bot.message.send(
    channel,
    someSendableComponent
);

const message = await Bot.message.send(
    channel,
    "Hello world!",
    someSendableComponent
);

// To a user (DM)
const message = await Bot.message.sendDM(
    userOrId,
    "You got a DM!"
);

const message = await Bot.message.sendDM(
    userOrId,
    someSendableComponent
);

const message = await Bot.message.sendDM(
    userOrId,
    "You got a DM!",
    someSendableComponent
);

// Several components at once
const message = await Bot.message.send(
    channel,
    [EmbedManager.success("Done"), SelectMenuManager.users("users_menu")]
);

// Success helper (channel or user)
await Bot.message.success(channelOrUser, "Command executed successfully");

// Error helper
await Bot.message.error(channelOrUser, "Something went wrong");
```

## Interaction Wrapper

The interaction wrapper centralizes how you reply to Discord interactions (`ChatInputCommandInteraction`, `ButtonInteraction`, `SelectMenuInteraction`, `ModalSubmitInteraction`, etc.) by providing a unified API on top of `interaction.reply`, `followUp`, `deferReply`, `deferUpdate` and `editReply`.

It leverages SendableComponent so you can send the same kind of content (embeds, selects, action rows, plain text) without caring about the low‑level Discord.js options.

### Core features
- Automatically decides between `reply()` and `followUp()` via `send()`, depending if the interaction has already been replied or not.
- Automatically decides between `deferReply()` and `deferUpdate()` via `defer()`, depending on the interaction type.

Wraps reply, followUp, and update/editReply with overloaded signatures accepting:

    string (plain text)

    SendableComponent | SendableComponent[] (embeds, selects, rows, containers)

    string + SendableComponent | SendableComponent[]

    optional ephemeral flag

Rejects invalid calls early via isRepliable() and returns false instead of throwing when the interaction cannot be replied to.

`update()` picks the right Discord method by itself :
- `editReply()` when the interaction is already acknowledged (`defer()`, `deferUpdate()`, `reply()`)
- `update()` for buttons, select menus and modals opened from a message
- returns `false` otherwise (e.g. a slash command that was never replied to)

### Usage
```ts
type InteractionComponent = SendableComponent | SendableComponent[]
type InteractionResult = Promise<InteractionResponse<boolean> | Message<boolean> | boolean>

// Main method
// send() — alias that uses reply() or followUp() depending on state
static async send(interaction: BaseInteraction, content: string, ephemeral?: boolean): InteractionResult
static async send(interaction: BaseInteraction, content: InteractionComponent, ephemeral?: boolean): InteractionResult
static async send(interaction: BaseInteraction, content: string, component: InteractionComponent, ephemeral?: boolean): InteractionResult

await Bot.interaction.send(interaction, "Hello!");
await Bot.interaction.send(interaction, someSendableComponent);
await Bot.interaction.send(interaction, "Payload", someSendableComponent, true); // ephemeral


// Secondary methods
// reply() — send a reply
static async reply(interaction: BaseInteraction, content: string, ephemeral?: boolean): InteractionResult
static async reply(interaction: BaseInteraction, content: InteractionComponent, ephemeral?: boolean): InteractionResult
static async reply(interaction: BaseInteraction, content: string, component: InteractionComponent, ephemeral?: boolean): InteractionResult

await Bot.interaction.reply(interaction, "Only you can see this", true); // ephemeral
await Bot.interaction.reply(interaction, someSendableComponent, true); // ephemeral
await Bot.interaction.reply(interaction, "Hello!", [someEmbed, someSelectMenu]);


// followUp() — send a follow‑up after a reply (any repliable interaction : commands, components, modals)
static async followUp(interaction: BaseInteraction, content: string, ephemeral?: boolean): InteractionResult
static async followUp(interaction: BaseInteraction, content: InteractionComponent, ephemeral?: boolean): InteractionResult
static async followUp(interaction: BaseInteraction, content: string, component: InteractionComponent, ephemeral?: boolean): InteractionResult

await Bot.interaction.followUp(interaction, someSendableComponent, true);  // ephemeral
await Bot.interaction.followUp(interaction, "More info here", someSendableComponent);


// update() — update a message component (buttons/selects) or editReply()
static async update(interaction: BaseInteraction, content: string): InteractionResult
static async update(interaction: BaseInteraction, content: InteractionComponent): InteractionResult
static async update(interaction: BaseInteraction, content: string, component: InteractionComponent): InteractionResult

await Bot.interaction.update(interaction, "New content", someSendableComponent);
await Bot.interaction.update(interaction, someSendableComponent);

// defer() — defer the interaction (deferReply or deferUpdate automatically)
// ephemeral is only used by commands : components and modals defer the message they come from
static async defer(interaction: BaseInteraction, ephemeral?: boolean): Promise<InteractionResponse<boolean> | void>

await Bot.interaction.defer(interaction);
await Bot.interaction.defer(interaction, true); // ephemeral deferReply()
```

<details>
  <summary>version 3.2.0 and older</summary>

- A plain string alone (`Bot.interaction.reply(interaction, "Hello!")`) and arrays of components were not accepted
- `followUp()` returned `false` for commands and modals, it only worked with buttons and select menus
- `update()` failed after `defer()` on a button / select menu, since it called `update()` on an already acknowledged interaction
- A `ContainerBuilder` sent through `Bot.interaction` missed the `IsComponentsV2` flag and was refused by Discord
- `defer()` had no `ephemeral` parameter

</details>