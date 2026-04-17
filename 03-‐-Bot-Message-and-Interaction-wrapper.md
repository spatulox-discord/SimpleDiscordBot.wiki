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
```


## Message Wrapper

### Main methods
```ts
Bot.message.send(channel, content) // → for channels (TextChannel, DMChannel, ThreadChannel or channel ID 
Bot.message.sendDM(user, content) // → for users (User, GuildMember or user ID string).
```

Both methods support the same flexible signatures for `content`:

    string (plain text)

    SendableComponent (embeds, selects, rows)

    MessageCreateOptions (full raw Discord.js options)


### Convenience helpers
```ts
Bot.message.success(channel | user, message: string): Promise<Message | null>;
Bot.message.error(channel | user, message: string): Promise<Message | null>;
```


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

    SendableComponent (embeds, selects, rows)

    optional ephemeral flag

Rejects invalid calls early via isRepliable() and returns false instead of throwing when the interaction cannot be replied to.

### Usage
```ts

// Main method
// send() — alias that uses reply() or followUp() depending on state
static async send(interaction: BaseInteraction, content: SendableComponent, ephemeral?: boolean): Promise<InteractionResponse<boolean> | Message<boolean> | boolean>
static async send(interaction: BaseInteraction, content: string, component: SendableComponent, ephemeral?: boolean): Promise<InteractionResponse<boolean> | Message<boolean> | boolean>

await Bot.interaction.send(interaction, someSendableComponent);
await Bot.interaction.send(interaction, "Payload", someSendableComponent, true); // ephemeral


// Secondary methods
// reply() — send a reply
static async reply(interaction: BaseInteraction, content: SendableComponent, ephemeral?: boolean): Promise<InteractionResponse<boolean> | Message<boolean> | boolean>
static async reply(interaction: BaseInteraction, content: string, component: SendableComponent, ephemeral?: boolean): Promise<InteractionResponse<boolean> | Message<boolean> | boolean>

await Bot.interaction.reply(interaction, someSendableComponent, true); // ephemeral
await Bot.interaction.reply(interaction, "Hello!", someSendableComponent);


// followUp() — send a follow‑up after a reply
static async followUp(interaction: BaseInteraction, content: SendableComponent, ephemeral?: boolean): Promise<InteractionResponse<boolean>  Message<boolean> | boolean>
static async followUp(interaction: BaseInteraction, content: string, component: SendableComponent, ephemeral?: boolean): Promise<InteractionResponse<boolean> | Message<boolean> | boolean>

await Bot.interaction.followUp(interaction, someSendableComponent, true);  // ephemeral
await Bot.interaction.followUp(interaction, "More info here", someSendableComponent);


// update() — update a message component (buttons/selects) or editReply()
static async update(interaction: BaseInteraction, content: SendableComponent): Promise<InteractionResponse<boolean> | Message<boolean> | boolean>
static async update(interaction: BaseInteraction, content: string, component: SendableComponent): Promise<InteractionResponse<boolean> | Message<boolean> | boolean>

await Bot.interaction.update(interaction, "New content", someSendableComponent);
await Bot.interaction.update(interaction, someSendableComponent);

// defer() — defer the interaction (deferReply or deferUpdate automatically)
static async defer(interaction: BaseInteraction): Promise<void>

await Bot.interaction.defer(interaction);
```