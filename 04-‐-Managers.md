# Overview
This page compile everything you need to know about the Managers system.<br>
All method inside all the Managers (except WebhookManager) are static.<br>
All Manager wiki's have been AI generated based on the code and manually reviewed


# What is `SendableComponent`
We can finally describe in details what is `SendableComponent` !!<br>
`SendableComponent` is a custom union type that groups all the kinds of data you can “attach” to a message or interaction reply in Discord (embeds, rows, selects, buttons, etc.).<br>It acts as a common interface used across the framework so that all your message‑related helpers (`Bot.message`, `Bot.interaction`, `Bot.log`) accept the same high‑level shape.

  ```ts
// This is a custom type which groups all thing which can be send in a message
// This can be discordjs builders, all type of SelectMenu, and ActionRowBuilder for messages only
export type SendableComponent = EmbedBuilder
    | ContainerBuilder
    | BaseSelectMenuBuilder<any>
    | ActionRowBuilder<MessageActionRowComponentBuilder>;
```

<details>
  <summary>Yapping about internal implementation...</summary>

In practice, `SendableComponent` is the output type of several managers such as `ComponentManager`, `EmbedManager`, `ButtonManager`, and `SelectMenuManager`.<br>
Each of these managers builds a specific kind of message chunk (embeds, buttons, selects, etc.), and returns something that fits into `SendableComponent`.<br>
This lets you write:
```ts
// With messages
Bot.message.send(channel, EmbedManager.success("This is working great !"));
Bot.message.send(channel, SelectMenuManager.users("users_menu"));
// Or with interactions
Bot.interaction.send(interaction, ComponentManager.success("This is working great !"));
// Or with logs
Bot.log.info(EmbedManager.success("This is working great !"));
```
without having to manually convert each manager’s result into a raw `MessageCreateOptions` or `InteractionReplyOptions`.

Every sender also accepts an **array** of `SendableComponent`, and handles Components V2 for you : as soon as a `ContainerBuilder` is part of the message, the `IsComponentsV2` flag is set, a text content becomes a `TextDisplay` on top of the message, and mixing it with an `EmbedBuilder` throws (Discord refuses embeds in a Components V2 message).
```ts
Bot.message.send(channel, [EmbedManager.success("Done"), SelectMenuManager.users("users_menu")]);
Bot.message.send(channel, "Some text", ComponentManager.success("Done")); // the text becomes a TextDisplay
```

`SendableComponent` is not meant to be used directly by the user most of the time. Instead, it’s a shared internal structure that:

    Unifies the “something you can send” shape across the framework.

    Lets SendableComponentBuilder convert string, SendableComponent, or MessageCreateOptions into proper Discord options.

    Ensures that all message‑ and interaction‑sending methods (Bot.message.send, sendDM, Bot.interaction.send, reply, followUp, Bot.log.info, warn, error, debug,  etc...) share the same type contract.

So you can think of `SendableComponent` as the common “language” your managers speak, and which the framework’s senders understand.

The type is exported, so you can use it in your own helpers : `import type {SendableComponent} from "@spatulox/simplediscordbot"`. The same goes for `UpdateOptions`, returned by every `toXXXUpdate()` helper (`toInteractionUpdate()`, `toMessageUpdate()`) :
```ts
export type UpdateOptions = InteractionUpdateOptions & InteractionEditReplyOptions & MessageEditOptions;
```
It fits `interaction.update()`, `interaction.editReply()` and `message.edit()` alike, and any variable or parameter typed with one of those three types.

</details>

<br><br>


# Message Manager
Message Managers are a group of utility managers that provide tools for working with messages in the bot.  
They handle things like embeds, components, charts and webhooks, and are designed to simplify message‑related operations.

<details>
  <summary>ComponentManager</summary>

## Component Manager

`ComponentManager` is a high‑level helper for Discord’s **Components V2** system. It lets you build rich, layout‑based messages using `ContainerBuilder`, `TextDisplay`, `Separator`, `media galleries`, `selects menu`, `files`, and `buttons`, without dealing directly with raw Discord.js builders or `MessageCreateOptions` / `InteractionReplyOptions`.

<br>

### Core concepts

- Output type: `ContainerBuilder` (a native discordjs Components‑V2 container of text, sections, separators, media, files, and buttons).  
- Always uses the `MessageFlags.IsComponentsV2` flag when sending.
- Can use `toMessage()` / `toMessageUpdate()` / `toInteraction()` / `toInteractionUpdate()` for basic discordjs sending method

<br>

### Main factory methods

```ts
export interface ComponentManagerCreate {
    title?: string | null,
    description?: string | null,
    color?: SimpleColor | null,
    thumbnailUrl?: string,
    separator?: SeparatorSpacingSize | false
}

ComponentManager.create(option?: ComponentManagerCreate): ContainerBuilder
```
Creates a base `ContainerBuilder` with optional title, description, color, thumbnail and separator.  
- `color`: uses `Bot.config.defaultSimpleColor` if not set, `SimpleColor.transparent` for no accent color.
- `description` and `separator` are added even without a `title` or a `thumbnailUrl`.

<details>
  <summary>version 3.2.0 and older</summary>

- `description` and `separator` were ignored when neither `title` nor `thumbnailUrl` was set
- `defaultSimpleColor: SimpleColor.black` (`0`) was replaced by the default color

</details>

```ts
ComponentManager.simple(description: string, color?: SimpleColor | null): ContainerBuilder
```
Quick helper for a simple container with one description text and a separator.

```ts
ComponentManager.success(description: string): ContainerBuilder
ComponentManager.debug(description: string): ContainerBuilder
ComponentManager.error(description: string): ContainerBuilder
```
Pre‑themed variants for `success`, `debug`, and `error` containers, each with a fixed title and color.  

<br>

### Field & layout helpers

```ts
type BasicText = {
    separator?: SeparatorSpacingSize | false;
    name?: string;
}
type OptionalText = BasicText & { value?: string; };
type RequiredText = BasicText & { value: string; };

type ComponentManagerFieldThumbnail = RequiredText & { thumbnailUrl: string };
type ComponentManagerFieldAccessory = OptionalText & { button: ButtonBuilder | ButtonBuilder[] };
export type ComponentManagerField = (ComponentManagerFieldAccessory | ComponentManagerFieldThumbnail | OptionalText)

// Some of the possible objects : 
{value: string, separator?: SeparatorSpacingSize | false}
{name: string, separator?: SeparatorSpacingSize | false}
{name: string, value: string, separator?: SeparatorSpacingSize | false}
{name: string, value: string, separator?: SeparatorSpacingSize | false, thumbnailUrl: string}
{name: string, value: string, separator?: SeparatorSpacingSize | false, button: ButtonBuilder | ButtonBuilder[]}

{value: string, separator?: SeparatorSpacingSize | false, thumbnailUrl: string}
{separator?: SeparatorSpacingSize | false, button: ButtonBuilder | ButtonBuilder[]}

```

```ts
ComponentManager.field(container: ContainerBuilder, field: ComponentManagerField): ContainerBuilder
```
**Adds content to the container** with flexible text display:
- **Text field**: `{ name, value }` (+ optional separator)
- **Button accessory**: `{ button }` OR `{ name, value, button }` (+ optional separator)  
- **Thumbnail accessory**: `{ name, value, thumbnailUrl }` (+ optional separator) // the thumbnail is the only one to require name & value

**Text rule**: `name` & `value` are **always paired** (both present OR both absent).

```ts
ComponentManager.fields(container: ContainerBuilder, fields: ComponentManagerField[]): ContainerBuilder
```
Adds multiple fields, disabling the last separator automatically if not explicitly set.

Separators are added through the `separator` option of `create()` / `field()` / `fields()` / `chart()` (`SeparatorSpacingSize.Small` by default for fields, `false` to disable it).

<br>

### Media, select menus, charts & files

```ts
ComponentManager.mediaGallery(container: ContainerBuilder, medias: {url: string, spoiler?: boolean}[]): ContainerBuilder
```
Adds a `MediaGalleryBuilder` with multiple `MediaGalleryItemBuilder` to the container.

```ts
export type SelectMenuList = StringSelectMenuBuilder | UserSelectMenuBuilder | RoleSelectMenuBuilder | MentionableSelectMenuBuilder | ChannelSelectMenuBuilder
ComponentManager.selectMenu(container: ContainerBuilder, selectMenu: SelectMenuList | SelectMenuList[]): ContainerBuilder
```
Wraps `SelectMenuList` (from `SelectMenuManager`) into `ActionRowBuilder` of select menus and adds them to the container.  

```ts
ComponentManager.chart(
    container: ContainerBuilder,
    chart: TextDisplayBuilder | TextDisplayBuilder[],
    separator?: SeparatorSpacingSize | false
): ContainerBuilder
```
Adds one chart, or a list of charts, built by [`ChartManager`](#chart-manager) to the container, instead of calling `container.addTextDisplayComponents()` yourself.  
Unlike `field()`, **no separator is added by default** : stacked charts are meant to be read as one block. Pass a `SeparatorSpacingSize` to get one after each chart.

```ts
ComponentManager.chart(container, ChartManager.progressBars([
    {label: "CPU", value: 32.7},
    {label: "Memory", value: 81.25},
]), SeparatorSpacingSize.Small)
```

```ts
interface ComponentManagerFileInput {
    buffer: Buffer;
    name: string;
    spoiler?: boolean;
}

ComponentManager.file(
    container: ContainerBuilder,
    file: ComponentManagerFileInput | ComponentManagerFileInput[]
): { container: ContainerBuilder, files: AttachmentBuilder[] }
```

<details>
    <summary>File Usage</summary>

```ts
const fileBuf = await fs.readFile("./handlers/commands/example.json")
const filesData: ComponentManagerFileInput[] = [
    {buffer: fileBuf, name: "file1.json", spoiler: true},
    {buffer: fileBuf, name: "file2.json"},
]
const {files} = ComponentManager.file(container, filesData) // Since discord works really weird, we put files reference inside the container, but the buffed files can't be put right now (not really like that but it's a simple explanation)

await channel.send(ComponentManager.toMessage(container, files)) // Buffed files goes here, you need to use toMessage()/toInteraction() in order to put file in the message/interaction.
// Equivalent as :
await channel.send({
    components: [container],
    files: files,
    flags: [MessageFlags.IsComponentsV2]
})
```

</details>

Adds one or more files (from `Buffer`) to the container and returns both the updated `ContainerBuilder` and a list of `AttachmentBuilder` to be passed to `files` when sending the message.

<br>

### Footer & conversion to send‑ready objects

```ts
ComponentManager.toMessage(
    container: ContainerBuilder,
    file?: AttachmentBuilder | AttachmentBuilder[] | null,
    footer?: boolean
): MessageCreateOptions
```
Converts a `ContainerBuilder` into a `MessageCreateOptions` that can be passed to `channel.send()`.  
- Adds a timestamped bot footer (`Bot.botName`, or `Bot` before the client is ready) if `footer === true`.  
- Sets `components: [container]` and `flags: [MessageFlags.IsComponentsV2]`.  
- Optionally includes `files` if provided.

```ts
ComponentManager.toInteraction(
    container: ContainerBuilder,
    file?: AttachmentBuilder | AttachmentBuilder[] | null,
    footer?: boolean,
    ephemeral?: boolean
): InteractionReplyOptions
```
Converts a `ContainerBuilder` into a `InteractionReplyOptions` that can be passed to `interaction.reply()`, with an optional `ephemeral` flag.  

```ts
ComponentManager.toInteractionUpdate(
    container: ContainerBuilder,
    file?: AttachmentBuilder | AttachmentBuilder[] | null,
    footer?: boolean
): UpdateOptions
```
Returns `UpdateOptions`, for `interaction.update()` (buttons, select menus and modals opened from a message) **and** `interaction.editReply()` (after `reply()` / `deferReply()` / `deferUpdate()`). It fits anywhere an `InteractionUpdateOptions`, an `InteractionEditReplyOptions` or a `MessageEditOptions` is expected.  
- Sets the `IsComponentsV2` flag, required to turn a deferred reply (or a legacy message) into a Components V2 message.

```ts
ComponentManager.toMessageUpdate(
    container: ContainerBuilder,
    file?: AttachmentBuilder | AttachmentBuilder[] | null,
    footer?: boolean
): UpdateOptions
```
Returns `UpdateOptions`, for `message.edit()` : edit a message already sent by the bot.  
- Sets the `IsComponentsV2` flag too : handy to refresh a dashboard built with [`ChartManager`](#chart-manager).

```ts
const message = await channel.send(ComponentManager.toMessage(buildDashboard()))
// later
await message.edit(ComponentManager.toMessageUpdate(buildDashboard()))
```

The footer is added to a **copy** of the container : the container you pass is never modified, so you can convert the same container several times.

<details>
  <summary>version 3.2.0 and older</summary>

- `toMessage()` / `toInteraction()` / `toInteractionEdit()` added the footer to the container itself : converting the same container twice stacked two footers
- `toInteractionEdit()` didn't set the `IsComponentsV2` flag and `toInteraction()` had no `ephemeral` parameter
- `toInteractionEdit()` existed (returning `InteractionEditReplyOptions` for `interaction.editReply()`), it is replaced by `toInteractionUpdate()` which takes the same parameters. `toMessageUpdate()` didn't exist

</details>

<br>

In practice, you typically:

    1. Build a container with `ComponentManager.create()` / `simple()` / `fields()` / `mediaGallery()` / `selectMenu()` / `chart()` / `file()`.  
    2. Pass the result into `Bot.message.send()` or `Bot.interaction.send()` as a `SendableComponent`‑compatible structure.  
or

    1. Build a container with `ComponentManager.create()` / `simple()` / `fields()` / `mediaGallery()` / `selectMenu()` / `chart()` / `file()`.  
    2. Convert it to message or interaction options using `toMessage()` / `toMessageUpdate()` / `toInteraction()` / `toInteractionUpdate()`.  
    3. Pass the result into `channel.send()`, `user.send()`, `member.send()`, `message.edit()` or `interaction.reply()` / `interaction.editReply()` / `interaction.update()`

</details>
<details>
  <summary>ChartManager</summary>

## Chart Manager

`ChartManager` draws text based charts for **Components V2**. Discord has no chart component, so gauges and curves are rendered with unicode blocks inside a `TextDisplayBuilder`, which you drop into a `ContainerBuilder` built by [`ComponentManager`](#component-manager).

```
CPU    : ███░░░░░░░ 32.7 %
Memory : ████████░░ 81.3 %
Disk   : ███░░░░░░░ 128 GB

CPU    : ▁▂▁▅▆▄▃▅█▇▅ 32.0 %
Memory : ▁▂▃▂▄▆█▇▇██ 81.0 %
```

<br>

### Core concepts

- Output type: `TextDisplayBuilder`, so a chart is a normal Components V2 text component.
- Static class, nothing to instantiate and nothing to register.
- **Each `TextDisplay` costs 1 component** against the 40 components budget of a message. The grouped forms (`progressBars()`, `sparklines()`) render every row into a *single* `TextDisplay`, so a six line dashboard costs 1 component instead of 6.
- Nothing is stateful : keep your series yourself and re-render.
- Drop a chart into a container with [`ComponentManager.chart(container, chart)`](#component-manager), which takes a single chart or a list of them.

<br>

### Main factory methods

```ts
ChartManager.progressBar(label: string, value: number, max?: number, options?: ProgressBarOptions): TextDisplayBuilder
```
One gauge, `CPU : ███░░░░░░░ 32.7 %`. `max` defaults to `100`.

```ts
ChartManager.progressBars(rows: ProgressBarRow[], options?: ProgressBarOptions): TextDisplayBuilder
```
Several gauges in a single `TextDisplay`, labels padded so the bars start at the same column.

```ts
ChartManager.sparkline(label: string, values: number[], options?: SparklineOptions): TextDisplayBuilder
```
A one line curve, `RAM : ▁▂▃▅▇█▆▄▃▂▁ 62 %`. One block per point, the latest value printed at the end because a curve alone carries no scale.

```ts
ChartManager.sparklines(rows: SparklineRow[], options?: SparklinesOptions): TextDisplayBuilder
```
Several curves stacked in a single `TextDisplay`, aligned the same way.

<br>

### Options

```ts
export interface ProgressBarOptions {
    width?: number      // bar width in characters, default 10
    filled?: string     // default "█"
    empty?: string      // default "░"
    showValue?: boolean // default true
    unit?: string       // default "%"
    decimals?: number   // default 1
    codeBlock?: boolean // default false
}

export interface SparklineOptions {
    min?: number        // fixed low bound, else deduced from the serie
    max?: number        // fixed high bound, else deduced from the serie
    maxPoints?: number  // keep only the N most recent points, default 50
    showValue?: boolean // default true
    unit?: string       // default ""
    decimals?: number   // default 1
    codeBlock?: boolean // default false
}

export interface SparklinesOptions extends SparklineOptions {
    sharedScale?: boolean // default false, see below
}

export interface ProgressBarRow { label: string; value: number; max?: number; options?: ProgressBarOptions }
export interface SparklineRow   { label: string; values: number[]; options?: SparklineOptions }
```

The per row `options` override the ones passed to `progressBars()` / `sparklines()`, which is how one row can be printed in `GB` while the others stay in `%`.

<br>

### Scaling stacked curves

By default every curve of `sparklines()` is scaled against **its own** min and max, so each one fills the whole height. That reads well alone, and badly in a stack : a metric that barely moves looks as dramatic as one going from 0 to 100.

```
CPU    : ▁▂▁▅▆▄▃▅█▇▅ 32.0 %     <- 9 to 55
Memory : ▁▂▃▂▄▆█▇▇██ 81.0 %     <- 70 to 81
Net    : ▁█▁▁█▁▁█▁▁█ 3.0 %      <- 2 to 3
```

`sharedScale: true` deduces one pair of bounds from **all** the series at once, so the rows become comparable and a quiet metric finally looks quiet :

```
CPU    : ▂▂▂▄▄▃▃▄▆▅▄ 32.0 %
Memory : ▇▇▇▇▇██████ 81.0 %
Net    : ▁▁▁▁▁▁▁▁▁▁▁ 3.0 %
```

It only fills the bounds you did not set yourself : an explicit `min` / `max`, on the call or on a single row, always wins. Use a fixed scale when successive renders must be comparable, and `sharedScale` when the rows must be comparable with each other.

<br>

### Alignment

Discord renders `TextDisplay` with a **proportional** font. The block characters all share the same width, so the bars always line up, but labels of different widths do not, even after padding. Pass `codeBlock: true` to wrap the render in a fenced block and get real monospace alignment, at the cost of the grey background and of any markdown in the labels.

<br>

### Edge cases

Nothing throws on bad input, something sane is rendered instead :

| Input | Render |
|---|---|
| `value > max` | Full bar |
| `value < 0`, or `max = 0` | Empty bar (no `NaN`, no division by zero) |
| A constant serie, `[5, 5, 5, 5]` | A straight line of middle blocks, `▄▄▄▄` |
| An empty serie `[]`, or an empty row list | `—` |
| A serie containing `NaN` / `Infinity` | Those points are dropped, the rest keeps its scale |

A flat serie has no scale, so there is nothing to normalise against. Rendering it as a straight line in the middle is the only reading that is not a lie : an empty or a full curve would both suggest a value the serie does not carry.

<br>

### Practical usage

```ts
import {ChartManager, ComponentManager} from "@spatulox/simplediscordbot";

const container = ComponentManager.create({title: "Host metrics"})

ComponentManager.chart(container, [
    ChartManager.progressBars([
        {label: "CPU", value: 32.7},
        {label: "Memory", value: 81.25},
        {label: "Disk", value: 128, max: 512, options: {unit: "GB", decimals: 0}},
    ]),
    ChartManager.sparklines([
        {label: "CPU", values: cpuHistory},
        {label: "Memory", values: memHistory},
    ], {unit: "%"}),
]);

await channel.send(ComponentManager.toMessage(container));
```

</details>
<details>
  <summary>EmbedManager</summary>

## Embed Manager

`EmbedManager` is a helper class for building standardized embeds in a Discord bot. It wraps `EmbedBuilder` into reusable patterns (`success`, `error`, `debug`, etc.) and also provides helpers to turn an `EmbedBuilder` into `MessageCreateOptions` or interaction‑reply options

<br>

### Core behavior

- Always sets a timestamp via `.setTimestamp(new Date())`
- Uses the bot’s configured `Bot.config.defaultSimpleColor` when no color is provided, `SimpleColor.transparent` for no color.  
- Automatically sets a footer with the bot’s name (`Bot.botName`, read from the Discord account) and icon, once the client is ready.  

<details>
  <summary>version 4.0.2 and older</summary>

- The footer was only set when `Bot.config.botName` was set

</details>

<br>

### Main factory methods

```ts
EmbedManager.create(color?: SimpleColor | null): EmbedBuilder
```
This is the base for all other helpers.

```ts
EmbedManager.simple(description: string, color?: SimpleColor | null): EmbedBuilder
EmbedManager.description(description: string): EmbedBuilder
```
- `simple()`: full‑styled embed with description, timestamp, and footer.  
- `description()`: minimal embed with only the description, **no** footer and **no** timestamp.  

```ts
EmbedManager.success(description: string): EmbedBuilder
EmbedManager.error(description: string): EmbedBuilder
EmbedManager.debug(description: string): EmbedBuilder
```
Pre‑themed embeds with:

- `success` → green‑ish, title `"Success"`  
- `error` → red‑ish, title `"Something went Wrong"`  
- `debug` → green‑ish, title `"Debug"`  

<br>

### Field helpers

```ts
EmbedManager.field(embed: EmbedBuilder, field: { name: string; value: string; inline?: boolean }): EmbedBuilder
EmbedManager.fields(embed: EmbedBuilder, fields: { name: string; value: string; inline?: boolean }[]): EmbedBuilder
```
Convenience wrappers around `EmbedBuilder#addFields` for:

- One field: `field(embed, { name, value, inline })`  
- Multiple fields: `fields(embed, fields[])`  

<br>

### Conversion to send‑ready objects

```ts
EmbedManager.toMessage(embed: EmbedBuilder): MessageCreateOptions
EmbedManager.toInteraction(embed: EmbedBuilder, ephemeral?: boolean): InteractionReplyOptions
EmbedManager.toInteractionUpdate(embed: EmbedBuilder): UpdateOptions
EmbedManager.toMessageUpdate(embed: EmbedBuilder): UpdateOptions
```
- `toMessage()`: returns `MessageCreateOptions` with `embeds: [embed]`, ready to be passed to `channel.send()`.  
- `toInteraction()`: returns `InteractionReplyOptions` with `embeds: [embed]` and optional ephemeral flag.  
- `toInteractionUpdate()`: returns `UpdateOptions` with `embeds: [embed]`, for `interaction.update()` and `interaction.editReply()`.  
- `toMessageUpdate()`: returns `UpdateOptions` with `embeds: [embed]`, for `message.edit()`.  

<details>
  <summary>version 3.2.0 and older</summary>

- `toInteractionEdit()` existed (returning `InteractionEditReplyOptions` for `interaction.editReply()`), it is replaced by `toInteractionUpdate()` which takes the same parameters. `toMessageUpdate()` didn't exist

</details>

<br>

In practice, you usually:

    1. Build an embed with `EmbedManager.success()` / `.error()` / `.simple()`.
    2. Fill it with `EmbedManager.field()` / `.fields()`.
    3. Pass it into `Bot.message.send()`, `Bot.interaction.send()`, `Bot.log.xxx()` as a `SendableComponent`‑compatible result.  

or

    1. Build an embed with `EmbedManager.success()` / `.error()` / `.simple()`.  
    2. Fill it with `EmbedManager.field()` / `.fields()`.
    3. Convert it to the right options shape using `toMessage()` / `toMessageUpdate()` / `toInteraction()` / `toInteractionUpdate()`.  
    4. Pass the result into `channel.send()`, `user.send()`, `member.send()`, `message.edit()` or `interaction.reply()` / `interaction.editReply()` / `interaction.update()`

</details>
<details>
  <summary>ReactionManager</summary>

## Reaction Manager

`ReactionManager` is a helper class for manipulating message reactions. It lets you programmatically add, remove, inspect, and clear reactions on any message of a text based channel (guild channels, threads and DMs), using clean `channel‑id` / `message‑id` identifiers instead of raw Discord.js calls.

<br>

### Core responsibilities

- Add a reaction to a message (emoji as string or `EmojiResolvable`).
- Remove a specific reaction from a given user.  
- Fetch all reactions on a message, including per‑emoji counts and reacting users.  
- Clear all reactions from a message.  


<br>


### Main methods

```ts
ReactionManager.add(channelId: string, messageId: string, emoji: string | EmojiResolvable): Promise<void>
```
Adds a reaction to a message in the specified text channel.  
- Throws if the channel is not found or not text‑based.  
- Logs success and failures via `Log.info` / `Log.error`.  

```ts
ReactionManager.remove(
    channelId: string,
    messageId: string,
    emoji: string,
    userId: string
): Promise<void>
```
Removes a reaction emoji from a specific user on a message.  
- Fetches the channel and message, then resolves the `MessageReaction` for that emoji.  
- `emoji` can be a unicode emoji (`"👍"`) or a custom emoji string (`"<:name:id>"`).  
- If the reaction or user is not found, it throws an error.  

```ts
ReactionManager.getAll(channelId: string, messageId: string): Promise<Reaction[]>
```
Fetches all reactions on a message as a typed list:

```ts
interface Reaction {
    emoji: any;
    count: number;
    users: User[];
}
```

- For each emoji, fetches the list of users who reacted (via `reaction.users.fetch()`).  
- Returns an array of `Reaction` objects for easy analysis or reaction‑role logic.

```ts
ReactionManager.clear(channelId: string, messageId: string): Promise<void>
```
Removes **all** reactions from a message.

<details>
  <summary>version 3.2.0 and older</summary>

- Only guild channels were supported (no DMs)
- `remove()` couldn't find a custom emoji given as `"<:name:id>"`

</details>

</details>
<details>
  <summary>WebhookManager</summary>

## Webhook Manager

`WebhookManager` is a helper class that wraps a named Discord webhook, letting you send messages on behalf of that webhook in any channel (or thread) using the same style as `Bot.message.send()`.

<br>

### Core behavior

- Manages **one named webhook per channel** for each instance, with optional avatar (local file or URL). The webhooks are cached per channel, so one instance can send in several channels.
- Lazily creates the webhook if it does not exist in the target channel.  
- Can send webhook in `ThreadChannel` : the webhook is then created in the parent channel.  
- Can send webhook in the text chat of a voice or stage channel, and in an announcement channel.  

<details>
  <summary>version 5.0.0 and older</summary>

- Only text channels and threads were accepted : sending in a voice, stage or announcement channel threw `is not a TextChannel nor a ThreadChannel`

</details>

<details>
  <summary>version 3.2.0 and older</summary>

- An instance only kept **one** webhook : the one of the first channel used. Sending to another channel afterwards sent the message in the first channel

</details>

<br>

### Constructor

```ts
new WebhookManager(client: Client, name: string, avatarPathOrUrl?: string)
```

- `client`: the Discord.js `Client` instance.  
- `name`: webhook name.
- `avatarPathOrUrl`: path to a local image file or a remote URL (HTTP/HTTPS).
- Looks for a webhook from discord with the same `name` owned by the bot; if not found, creates a new one in the appropriate text channel.

<br>

### Avatar handling
If you're using a local file, the webhook manager class load the avatar based on a relative path where the command to launch the bot is executed.

<br>

### Sending messages

Resolves a channel by ID and ensures it is text‑based.

```ts
async send(
    channelId: Snowflake,
    content: string | SendableComponent | SendableComponent[] | WebhookMessageCreateOptions
): Promise<Message | null>
```

- Resolves the webhook for the given channel.
    - The targeted channel can be a thread
- Returns the resulting `Message` or `null` on error, with failures logged via `Bot.log.error`.  

<br>

### Quick success / error helpers

```ts
async success(channelId: Snowflake, message: string): Promise<Message | null>
async error(channelId: Snowflake, message: string): Promise<Message | null>
```

- Use `EmbedManager.success()` / `EmbedManager.error()` internally and pass the embed as a `SendableComponent` to `send()`.  
- Provide a convenient way to send styled success/error messages through the webhook.  

<br>

### Destroying the webhook

```ts
async delete(channelId: Snowflake, reason?: string): Promise<void>
```

- Deletes the webhook managed by this instance in that channel (the parent channel for a thread).  
- Logs info / warnings if the webhook is already gone or deletion fails.  

<br>

### Typical usage

In practice, you:

1. Instantiate a `WebhookManager` with a name and optional avatar path/URL.  
2. Call `send(channelId, ...)` to send regular messages, components, or raw options as if it were a `Bot.message`‑style channel.  
3. Optionally clean up the webhook via `delete()` when no longer needed.  

```ts
const web = new WebhookManager(client, "WebhookName", "./avatar.png")
// or
const web = new WebhookManager(client, "WebhookName", "https://linux.com/logo.png")

web.send(targetChannel, "Things are working great !")
web.send(targetChannel, EmbedManager.success("Things are working great !"))
web.send(targetChannel, ComponentManager.success("Things are working great !"))

```

</details>

<br>

# Interactive Manager
Interactive Managers are a group of managers that handle interactive elements the end user can interact with, such as buttons, modals, select menus, and pagination interfaces.

<details>
  <summary>ButtonManager</summary>

## Button Manager

`ButtonManager` is a helper class for building and organizing Discord buttons and button‑based action rows. It wraps `ButtonBuilder` and `ActionRowBuilder<ButtonBuilder>` into reusable patterns and makes it easy to convert button setups into `MessageCreateOptions` or interaction‑reply options compatible with `Bot.message` / `Bot.interaction`.

<br>

### Core concepts

- Manages `ButtonBuilder` instances with consistent API: always provide `customId`, optional `label`, `emoji`, and `disabled` state.
- Wraps Discord’s `ButtonStyle` (Primary, Secondary, Success, Danger, Link) into named helpers.
- Handles row‑creation and ensures buttons are packed into `ActionRowBuilder<ButtonBuilder>` when converting to message/interaction options.

<br>

### Button creation helpers

```ts
export interface ButtonOptions {
    label?: string;
    emoji?: string;
    customId: string;
    disabled?: boolean;
}
```

```ts
ButtonManager.create(options: ButtonOptions & { style: ButtonStyle }): ButtonBuilder
```
Creates a `ButtonBuilder` with:

- `customId`  
- `label` (defaults to `"Button"` only when there is neither a `label` nor an `emoji` : an emoji only button has no label)  
- `style`  
- `disabled` (defaults to `false`)  
- Optional `emoji` if set.  

```ts
ButtonManager.primary(options: ButtonOptions): ButtonBuilder
ButtonManager.success(options: ButtonOptions): ButtonBuilder
ButtonManager.secondary(options: ButtonOptions): ButtonBuilder
ButtonManager.danger(options: ButtonOptions): ButtonBuilder
```
Shortcuts for common button styles, each calling `create()` with the corresponding `ButtonStyle`.  

```ts
ButtonManager.link(
    options: Omit<ButtonOptions & { url: string, label: string }, "customId">
): ButtonBuilder
```
Creates a **link** button with `ButtonStyle.Link` and `url`.  
- Does not use `customId`, as Discord link buttons cannot have one. [web:87]  
- Optionally sets `emoji`.  

```ts
ButtonManager.confirm(customId: string): ButtonBuilder
ButtonManager.cancel(customId: string): ButtonBuilder
```
- `confirm` → `success({ customId, label: "Confirm" })`  
- `cancel` → `danger({ customId, label: "Cancel" })`  

These are handy for quick yes/no or confirm‑cancel flows.  

<br>

### Row helpers

```ts
ButtonManager.row(but: ButtonBuilder | ButtonBuilder[]): ActionRowBuilder<ButtonBuilder>
```
Wraps one or more buttons into an `ActionRowBuilder<ButtonBuilder>`, enforcing the Discord limit of up to **5 buttons per row**.
- If given an array, slices it to at most 5 buttons.  

<br>

### Conversion to send‑ready options

```ts
// One button, one row, or an array mixing buttons and rows
export type ButtonInput = ButtonBuilder | ActionRowBuilder<ButtonBuilder> | (ButtonBuilder | ActionRowBuilder<ButtonBuilder>)[];
```

```ts
ButtonManager.toMessage(
    button: ButtonInput
): MessageCreateOptions
```
Returns a `MessageCreateOptions` object

```ts
ButtonManager.toInteraction(
    button: ButtonInput,
    ephemeral?: boolean
): InteractionReplyOptions
```
Return an `InteractionReplyOptions` with an optional `ephemeral` flag.  

```ts
ButtonManager.toInteractionUpdate(
    button: ButtonInput
): UpdateOptions
```
Returns `UpdateOptions`, for `interaction.update()` (buttons, select menus and modals opened from a message) **and** `interaction.editReply()` (after `reply()` / `deferReply()` / `deferUpdate()`). It fits anywhere an `InteractionUpdateOptions`, an `InteractionEditReplyOptions` or a `MessageEditOptions` is expected.  

```ts
ButtonManager.toMessageUpdate(
    button: ButtonInput
): UpdateOptions
```
Returns `UpdateOptions`, for `message.edit()` : edit a message already sent by the bot.  

With an array, consecutive buttons are grouped by **5 per row** (like `row()`), and `ActionRowBuilder`s are kept as they are :
```ts
ButtonManager.toMessage([b1, b2, b3])                    // 1 row  : [b1, b2, b3]
ButtonManager.toMessage([b1, b2, b3, b4, b5, b6, b7])    // 2 rows : [b1 … b5] [b6, b7]
ButtonManager.toMessage([ButtonManager.row([b1, b2]), b3]) // 2 rows : [b1, b2] [b3]
```

<details>
  <summary>version 3.2.0 and older</summary>

- An array of buttons put **each button on its own row** (so more than 5 buttons failed)
- An emoji only button got the `"Button"` label
- `toInteractionEdit()` existed (returning `InteractionEditReplyOptions` for `interaction.editReply()`), it is replaced by `toInteractionUpdate()` which takes the same parameters. `toMessageUpdate()` didn't exist

</details>

<br>

### Practical usage

In practice, you typically:

1. Create individual buttons with `primary()`, `success()`, `confirm()`, etc.  
2. Put them into rows with `row(buttons)`.  
3. Convert the result into message / interaction options via `toMessage()` / `toMessageUpdate()` / `toInteraction()` / `toInteractionUpdate()`
4. Pass it to `Bot.message.send()` or `Bot.interaction.send()` or to `channel.send()` / `user.send()`

</details>

<details>
  <summary>ModalManager</summary>

## Modal Manager

`ModalManager` is a helper class for building Discord modals (`ModalBuilder`) with a simple, typed API. It centralizes common patterns like simple‑input modals, title‑and‑description forms, date/number/phone inputs, and field‑adding helpers, while still exposing the underlying `ModalBuilder` for full control.

<br>

### Core concepts

- Uses `ModalBuilder` and `TextInputBuilder` under the hood, with `LabelBuilder` to group labels and inputs. [web:99][web:105]  
- Exposes `ModalFieldType`‑based fields (`SHORT`, `LONG`, `NUMBER`, `DATE`, `PHONE`) so you can describe inputs in a structured way instead of raw builders.  
- Designed to be used with `interaction.showModal(modal)` from your command or button handler.

<br>

### Modal creation helpers

```ts
ModalManager.create(modalTitle: string, customId: string): ModalBuilder
```
Creates a base `ModalBuilder` with:

- `title`  
- `customId`  

Used as the foundation for all higher‑level helpers.  

```ts
ModalManager.simple(
    customId: string,
    modalTitle: string | null,
    field: ModalField
): ModalBuilder
```
Creates a modal with **one** input field.  
- `field` is a `ModalField` (`label`, optional `customId`, `value`, `required`, and `type`).  
- The field’s `customId` is `field.customId`, or auto‑generated as `${customId}_input`.  
- A `null` `modalTitle` falls back to the bot name (`Bot.botName`), or `Bot` before the client is ready.  

```ts
ModalManager.titleDescription(
    customId: string,
    modalTitle: string,
    title: Omit<TextModalField, "type">,
    description: Omit<TextModalField, "type">
): ModalBuilder
```
Preset for a two‑field form:

- Title → `SHORT` text input, `customId` : `${customId}_title`.  
- Description → `LONG` (paragraph) text input, `customId` : `${customId}_desc`.  
- The `value` of each field prefills the input.  

```ts
ModalManager.date(
    customId: string,
    modalTitle?: string,
    inputLabel?: string,
    suffix?: boolean
): ModalBuilder
```
Quick modal for a single `DATE`‑type field.  
- Suggests the format `YYYY‑MM‑DD` / `DD‑MM‑YYYY` / `DD/MM/YYYY` / `YYYY/MM/DD` in the placeholder.

```ts
ModalManager.number(
    customId: string,
    modalTitle?: string,
    inputLabel?: string,
    suffix?: boolean
): ModalBuilder
```
Modal with a numeric (`SHORT`) input field.

```ts
ModalManager.phone(
    customId: string,
    modalTitle?: string,
    inputLabel?: string,
    suffix?: boolean
): ModalBuilder
```
Modal with a `PHONE`‑type input, also `SHORT`‑style with a slightly longer max length.  

These three presets **suffix the customId of the modal** by default. Pass `suffix: false` to keep the given `customId` :

| Preset | `suffix: true` (default) | `suffix: false` |
|---|---|---|
| `date("mod")` | modal `mod_date`, input `mod_date_input` | modal `mod`, input `mod_input` |
| `number("mod")` | modal `mod_number`, input `mod_number_input` | modal `mod`, input `mod_input` |
| `phone("mod")` | modal `mod_phone_number`, input `mod_phone_number_input` | modal `mod`, input `mod_input` |

```ts
ModalManager.date("birthday")                           // interaction.customId === "birthday_date"
ModalManager.date("birthday", undefined, undefined, false) // interaction.customId === "birthday"
```

<br>

### Field‑adding helpers

```ts
interface BaseModalField {
    label: string;
    customId?: string;  // default `${modalCustomId}_${label}` (add()) or `${modalCustomId}_input` (simple())
    value?: string
    required?: boolean; // default false
}

interface TextModalField extends BaseModalField {
    type: ModalFieldType.SHORT | ModalFieldType.LONG | ModalFieldType.NUMBER | ModalFieldType.PHONE;
    placeholder?: string;
}

interface DateModalField extends BaseModalField {
    type: ModalFieldType.DATE;
}

export type ModalField = TextModalField | DateModalField;

ModalManager.add(modal: ModalBuilder, field: ModalField | ModalField[]): ModalBuilder
```
Fluent method to add one or more fields to an existing `ModalBuilder`.  
- Each field uses its `customId`, or an auto‑generated one : `${modalCustomId}_${label}`.  
- Prefer an explicit `customId` when the label contains spaces or accents, or when two fields share the same label.  
- Adds a `LabelBuilder` per field to the modal.  

This lets you build a modal incrementally:

```ts
const modal = ModalManager.create("Survey", "survey_modal");
ModalManager.add(modal, [
    { label: "Name",     type: ModalFieldType.SHORT, required: true },  // customId : "survey_modal_Name"
    { label: "Email",    type: ModalFieldType.SHORT, customId: "email" },
    { label: "Your message", type: ModalFieldType.LONG, customId: "message" }
]);
```

<br>

### Data parsing helpers

```ts
ModalManager.parseNumber(value: string): number | null
```
Parses a string as an integer, returning `null` if invalid.  

```ts
ModalManager.parseDate(value: string): Date | null
```
Parses several common date formats:

- `YYYY-MM-DD`  
- `DD-MM-YYYY`  
- `DD/MM/YYYY`  
- `YYYY/MM/DD`  

Returns a valid `Date` object or `null` if the string doesn’t match or is an impossible date (`31/02/2024` returns `null` instead of rolling over to March).

<details>
  <summary>version 3.2.0 and older</summary>

- `titleDescription()` ignored the `value` of its fields
- `ModalField` had no `customId`, and `date()` / `number()` / `phone()` had no `suffix` parameter (always suffixed)
- `parseDate()` accepted impossible dates like `31/02/2024`, which became `02/03/2024`

</details>

<br>

### Practical usage

In practice, you typically:

1. Choose a preset (`simple`, `date`, `titleDescription`, etc.) or start from `create()` and `add()` fields manually.  
2. Pass the resulting `ModalBuilder` into `interaction.showModal()`.  
3. In the `interaction.isModalSubmit()` handler, read values and optionally parse them with `parseNumber` / `parseDate` for type‑safe handling.  

</details>

<details>
  <summary>PaginationManager</summary>

## Pagination Manager

`PaginationManager` is a helper class that creates simple button‑based pagination for arrays of pages (`embed` + optional `content`). It replies to the interaction itself, then lets the user navigate between pages with “first / previous / next / last” buttons, the middle button showing the current page (`1/3`).

<br>

### Core concepts

- A page is defined as:

```ts
export interface PaginationPage {
    embed: EmbedBuilder;
    content?: string;
}

export interface PaginationOptions {
    time?: number;       // total lifetime in ms, default 60000
    idle?: number;       // stops after this many ms without any click, default 15000
    ephemeral?: boolean; // only used when the interaction isn't acknowledged yet, default false
}
```

- Uses `ButtonManager` to generate the row of navigation buttons.  
- The collector is bound to the **pagination message only**, and only listens to its own buttons : other buttons of the channel are never touched.  
- Only the user who triggered the interaction can navigate. Other users get an ephemeral “Only the user who opened this pagination can use it” message.

<br>

### Main method

```ts
PaginationManager.send(
    interaction: RepliableInteraction,
    pages: PaginationPage[],
    options?: PaginationOptions
): Promise<InteractionCollector<ButtonInteraction> | null>
```

- Replies to the interaction with the first page, or edits the reply if the interaction was already deferred / replied.  
- Returns the collector (you can listen to it or stop it manually), or `null` and logs an error if `pages` is empty.  

<br>

### Button & interaction flow

- Creates a row of five `ButtonManager.secondary()` buttons :

  - `⏪` first page  
  - `⬅️` previous page  
  - `1/3` current page / page count : display only, always disabled  
  - `➡️` next page  
  - `⏩` last page  

- The custom‑IDs are scoped to the interaction ID (`pag_${interaction.id}_first`, …) so multiple paginators on the same channel won’t clash.
- First / previous are disabled on the first page, next / last on the last one.
- When the collector ends (`time` or `idle` reached), every button is disabled.

<br>

### Practical usage

```ts
const pages: PaginationPage[] = members.map((chunk, i) => ({
    embed: EmbedManager.simple(chunk.join("\n")).setTitle(`Members (${i + 1}/${members.length})`)
}));

await PaginationManager.send(interaction, pages, {time: Time.minute.MIN_05.toMilliseconds()});
```

<details>
  <summary>version 3.2.0 and older</summary>

- `PaginationManager` was not exported by the package
- The API was `PaginationManager.create(pages, interaction, options)`, returning `{collector, replyContent}` : you had to send `replyContent` yourself
- The collector listened to **every** button of the channel clicked by the user (hijacking buttons of other messages), and the middle button was a `⏹️` stop button
- The buttons were not disabled at the end, and emoji only buttons got a `"Button"` label

</details>

</details>

<details>
  <summary>SelectMenuManager</summary>

## Select Menu Manager

`SelectMenuManager` is a helper class for building Discord select menus (`StringSelectMenu`, `UserSelectMenu`, `RoleSelectMenu`, `MentionableSelectMenu`, `ChannelSelectMenu`) and wrapping them into `ActionRowBuilder`. It exposes a simple API to create ready‑to‑send select‑menu layouts for both messages and interactions.

<br>

### Core concepts

- A select option is defined as:

```ts
type SelectMenuCreateOption = {
    label: string;
    value: string;
    description?: string;
    emoji?: string;
}
```

- A `SelectMenuList` is a union of all select‑menu types:

```ts
type SelectMenuList = StringSelectMenuBuilder
    | UserSelectMenuBuilder
    | RoleSelectMenuBuilder
    | MentionableSelectMenuBuilder
    | ChannelSelectMenuBuilder;
```

- The manager also provides `toMessage()` / `toMessageUpdate()` / `toInteraction()` / `toInteractionUpdate()` helpers to convert menus into `MessageCreateOptions` or interaction‑reply options (with or without ephemeral flag).

<br>

### Basic string select helpers

```ts
SelectMenuManager.create(customId: string, placeholder?: string): StringSelectMenuBuilder
```
Creates a base `StringSelectMenuBuilder` with:

- `customId`  
- `placeholder` (default `"Select an option..."`)  
- `minValues: 1`, `maxValues: 1`  

```ts
SelectMenuManager.simple(
    customId: string,
    options: SelectMenuCreateOption[],
    placeholder?: string
): StringSelectMenuBuilder
```
Creates a `StringSelectMenu` from a list of `SelectMenuCreateOption`, mapping each to a `StringSelectMenuOptionBuilder` internally.

```ts
SelectMenuManager.option(option: SelectMenuCreateOption): StringSelectMenuOptionBuilder
SelectMenuManager.option(options: SelectMenuCreateOption[]): StringSelectMenuOptionBuilder[]
```
Builds one `StringSelectMenuOptionBuilder`, or several at once, from `SelectMenuCreateOption`s. Handy to add options to a menu built by `create()` :

```ts
const menu = SelectMenuManager.create("color_menu", "Pick a color")
menu.addOptions(SelectMenuManager.option([
    {label: "Red", value: "red", emoji: "🟥"},
    {label: "Blue", value: "blue", emoji: "🟦"},
]))
```

<br>

### Paginated string select menus

```ts
SelectMenuManager.paginated(
    customId: string,
    options: SelectMenuCreateOption[],
    pageSize: number
): ActionRowBuilder<MessageActionRowComponentBuilder>[]
```
Splits a long list of options into multiple pages, returning up to **5 rows** of `StringSelectMenu` per page.

- Each page gets its own `StringSelectMenu` with `customId_page_X` and `placeholder: "Page X"`.  
- Useful for large option lists that would otherwise exceed UI limits.  

<br>

### Predefined select‑menu types

```ts
SelectMenuManager.users(customId: string, placeholder?: string): UserSelectMenuBuilder
SelectMenuManager.roles(customId: string, placeholder?: string): RoleSelectMenuBuilder
SelectMenuManager.mentionables(customId: string, placeholder?: string): MentionableSelectMenuBuilder
SelectMenuManager.channels(
    customId: string,
    placeholder?: string,
    channelTypes?: ChannelType[]
): ChannelSelectMenuBuilder
```
Convenient constructors for:

- User‑only picks  
- Role‑only picks  
- “mentionable” (users + roles)  
- Channel‑only picks (with optional `channelTypes`)  

All default to `minValues: 1`, `maxValues: 25` to match Discord limits.

<br>

### Row & configuration helpers

```ts
SelectMenuManager.row<T extends MessageActionRowComponentBuilder>(
    component: T
): ActionRowBuilder<MessageActionRowComponentBuilder>
```
Wraps a single component (select menu / button, etc.) into an `ActionRowBuilder`.

```ts
SelectMenuManager.rows(...components: MessageActionRowComponentBuilder[]): ActionRowBuilder<MessageActionRowComponentBuilder>[]
```
Creates up to 5 rows from an array of components, enforcing the 5‑row maximum.  

```ts
SelectMenuManager.placeholder(menu: StringSelectMenuBuilder, placeholder: string): StringSelectMenuBuilder
SelectMenuManager.minMax(menu: StringSelectMenuBuilder, min: number, max: number): StringSelectMenuBuilder
SelectMenuManager.disabled(menu: StringSelectMenuBuilder, disabled: boolean): StringSelectMenuBuilder
```
Fluent helpers to tweak:

- `placeholder`  
- `minValues` / `maxValues` (capped to 25)  
- `disabled` state  

<br>

### Conversion to send‑ready options

```ts
SelectMenuManager.toMessage(
    menus: SelectMenuList | SelectMenuList[] | ActionRowBuilder<MessageActionRowComponentBuilder> | ActionRowBuilder<MessageActionRowComponentBuilder>[]
): MessageCreateOptions
```
Converts the input into a `MessageCreateOptions` object with `components` set to one or more action rows of select menus. 

```ts
SelectMenuManager.toInteraction(
    menus: SelectMenuList | SelectMenuList[] | ActionRowBuilder<MessageActionRowComponentBuilder> | ActionRowBuilder<MessageActionRowComponentBuilder>[],
    ephemeral?: boolean
): InteractionReplyOptions
```
Return an `InteractionReplyOptions` with optional ephemeral flags.  

```ts
SelectMenuManager.toInteractionUpdate(
    menus: SelectMenuList | SelectMenuList[] | ActionRowBuilder<MessageActionRowComponentBuilder> | ActionRowBuilder<MessageActionRowComponentBuilder>[]
): UpdateOptions
```
Returns `UpdateOptions`, for `interaction.update()` (buttons, select menus and modals opened from a message) **and** `interaction.editReply()` (after `reply()` / `deferReply()` / `deferUpdate()`). It fits anywhere an `InteractionUpdateOptions`, an `InteractionEditReplyOptions` or a `MessageEditOptions` is expected.  

```ts
SelectMenuManager.toMessageUpdate(
    menus: SelectMenuList | SelectMenuList[] | ActionRowBuilder<MessageActionRowComponentBuilder> | ActionRowBuilder<MessageActionRowComponentBuilder>[]
): UpdateOptions
```
Returns `UpdateOptions`, for `message.edit()` : edit a message already sent by the bot.  

<details>
  <summary>version 3.2.0 and older</summary>

- `toInteractionEdit()` existed (returning `InteractionEditReplyOptions` for `interaction.editReply()`), it is replaced by `toInteractionUpdate()` which takes the same parameters. `toMessageUpdate()` didn't exist

</details>

<br>

### Practical usage

In practice, you typically:

1. Create one or more menus (e.g. `simple()`, `paginated()`, `users()`, `channels()`) with `SelectMenuManager`.  
2. Optionnaly wrap them into rows with `row()` / `rows()` to be under the message.
3. Pass them into `Bot.message.send()` or `Bot.interaction.send()`.  

or

1. Create one or more menus (e.g. `simple()`, `paginated()`, `users()`, `channels()`) with `SelectMenuManager`.  
2. Optionnaly wrap them into rows with `row()` / `rows()` to be under the message.
3. Convert to message / interaction options via `toMessage()` / `toMessageUpdate()` / `toInteraction()` / `toInteractionUpdate()` and pass them into `channel.send()`, `user.send()`, `message.edit()` or the interaction.  

</details>

<br>

# GuildManager
 GuildManager is a class which compile everything related to Discord guilds

<details>
  <summary>GuildManager</summary>

## Guild Manager

`GuildManager` is the central hub for interacting with Discord guilds (servers) in your bot. It exposes a high‑level API to find guilds, list members, manage bans, move voice‑channel users, and reuse sub‑managers like `role`, `user`, `channel`, and `invite`.

<br>

### Sub‑managers

```ts
GuildManager.role;
GuildManager.user;
GuildManager.channel;
GuildManager.invite;
```

- `role` → manage roles on members (add, remove, toggle, check).  
- `user` → work with guild members, including voice‑actions and moderation.  
- `channel` → access channel‑type‑specific helpers (text, forums, etc.).  
- `invite` → create, list, and delete invites.  

These are static references so you can call helpers like `GuildManager.role.toggle(...)` or `GuildManager.user.rename(...)`.

<br>

### Guild listing & lookup

```ts
GuildManager.list(): Guild[]
```
Returns all guilds the bot is in, as an array of `Guild` objects.  

```ts
GuildManager.find(guild_id: string): Promise<Guild | null>
```
Finds a guild by ID, using the cache first, then fetch it if needed.  
- Returns `null` and logs an error if the guild cannot be found.  

<br>

### Channel & member lookup

```ts
GuildManager.searchChannel(guildId: string, channelId: string): Promise<Channel | null>
```
You should user GuildManager.channel.[type].find()<br>
Searches for a channel (any type) inside a specific guild, using `GuildManager.channel.findInGuild()`.

```ts
GuildManager.searchMember(guildId: string, memberId: string): Promise<GuildMember | null>
GuildManager.isMemberInGuild(guildId: string, memberId: string): Promise<boolean>
```
- `searchMember` → fetches a `GuildMember` from a guild, with logging and error handling.  
- `isMemberInGuild` → checks whether a user is still a member of the guild, using `GuildManager.user.isInGuild()`.  
- Both are thin helpers built on top of the user‑manager layer.  
- Like every member method of the framework, they take `(guildId, memberId)`.

<details>
  <summary>version 3.2.0 and older</summary>

- Both took `(memberId, guildId)`, and passed wrong arguments to the user manager : `searchMember()` looked for the guild id as a member, `isMemberInGuild()` swapped the ids

</details>

<br>

### Member list & ban utilities

```ts
GuildManager.fetchAllMembers(
    guildId: string | Guild,
    MAX_ATTEMPTS?: number,
    RETRY_DELAY?: number
): Promise<Collection<string, GuildMember>>
```
Fetches all members of a guild with retry logic for heavy operations.  
- Returns a `Collection` of `GuildMember`s, or throws after all attempts fail. [web:171]  

```ts
GuildManager.listban(guildId: string, limit?: number): Promise<GuildBan[]>
```
Lists all bans (or up to `limit`) from a guild.  
- Throws an error if the guild cannot be resolved or bans cannot be fetched.  

<br>

### Voice‑channel move helper

```ts
GuildManager.moveMember(
    memberId: string,
    fromChannelId: string,
    toChannelId: string
): Promise<boolean>
```
Moves a member from one voice/stage channel to another.  
- Validates that:
  - The member is in `fromChannelId`.  
  - Both channels are voice/stage channels.  
- Returns `true` on success, `false` on error, with detailed logging.  

<br>

### Typical usage

In practice, you:

- Use `GuildManager.find(guildId)` and `list()` as your main entry points to guild‑scoped operations.  
- Use `role`, `user`, `channel`, and `invite` for specific actions (roles, moderation, channels, invites).  
- Call `fetchAllMembers()` when you need full member lists (e.g. stats, analytics).  
- Call `moveMember()` when implementing voice‑management commands or systems.  

</details>

<details>
  <summary>GuildManager.role</summary>

## Role Manager

`GuildManager.role` is a helper class for managing guild roles on `GuildMember` objects. It provides simple, cache‑based operations to `add`, `remove`, `toggle`, and check roles without directly dealing with Discord’s `member.roles` API.

<br>

### Core behavior

- Works only on **cached roles** (no automatic role fetching) : the guild roles for `add()` / `toggle()`, the member roles for `remove()` / `hasRole()`.  
- A role can be given by ID or by name (case‑insensitive) : the ID is tried first, then the name.  
- Logs detailed info/errors for each operation, making it easy to debug role‑based logic.  

<br>

### Add / remove roles

```ts
GuildManager.role.add(member: GuildMember, roleId: Snowflake): Promise<boolean>
```
Adds a role to a member.  
- Returns `false` if the role is not found in cache or the Discord API call fails.  

```ts
GuildManager.role.remove(member: GuildMember, roleIdOrName: Snowflake | string): Promise<boolean>
```
Removes a role by ID or name.  
- Supports `roleId` (string ID) or role name (case‑insensitive).  
- Returns `false` if the role is not found or the API call fails.  

<br>

### Toggle roles

```ts
GuildManager.role.toggle(member: GuildMember, roleIdOrName: Snowflake | string): Promise<'added' | 'removed'>
```
Toggles a role on a member:  
- If the member already has the role → `remove` and return `'removed'`.  
- If the member does not have it → `add` and return `'added'`.  
- Throws an error if the role cannot be found in the guild.  

<details>
  <summary>version 3.2.0 and older</summary>

- `toggle()` searched the role in the member roles only, so it could never add a role the member didn't have (it threw "Role not found")
- `remove()` / `hasRole()` considered any 18 characters string as an ID : a role whose name was 18 characters long couldn't be found by name

</details>

<br>

### Check role membership

```ts
GuildManager.role.hasRole(member: GuildMember, roleIdOrName: Snowflake | string): boolean
```
Checks whether the member has the specified role, by either:
- `roleId` (exact ID match in cache).  
- Role name (case‑insensitive string match).  

Returns `true` or `false` synchronously.  

<br>

### Typical usage

In practice, you:

- Use `add()` / `remove()` for one‑off role assignments or removals (e.g. verification, auto‑roles).  
- Use `toggle()` for “join‑leave‑toggle”‑style flows (e.g. self‑assignable roles via buttons/selects).  
- Use `hasRole()` to gate behavior or display based on a member’s role state.  

All methods are designed to work with already‑fetched `GuildMember` instances, so make sure to resolve the member before calling `GuildManager.role`.  

</details>
<details>
  <summary>GuildManager.user</summary>

## GuildUserManager

- Looking up a `GuildMember` in a specific guild.  
- Checking membership.  
- Sending DMs with flexible content (string, `SendableComponent`, or raw options).  

<br>

### Member lookup

```ts
GuildManager.user.findInGuild(guild: string | Guild, memberId: string): Promise<GuildMember | null>
```
Fetches a `GuildMember` from a guild, either via ID or an already‑resolved `Guild` object.  
- Uses the cache first, then fetch if needed.  

```ts
GuildManager.user.isInGuild(guildId: string, userId: string): Promise<boolean>
```
Checks whether a user is still present in a guild.  
- Fetch to force the confirmation
- Returns `false` if the guild is not available or the member is unknown.  

<br>

### Sending DMs

```ts
GuildManager.user.send(
    user_id_or_user: string | User | GuildMember,
    content_or_component_or_options: string | SendableComponent | SendableComponent[] | MessageCreateOptions,
    component?: SendableComponent | SendableComponent[]
): Promise<Message>

GuildManager.user.send(user, "Things are working great !")
GuildManager.user.send(user, "Title", EmbedManager.success("Things are working great !"))
GuildManager.user.send(user, EmbedManager.success("Things are working great !"))
```
Sends a DM with the same overloads as `Bot.message.send()`:

- Pure text (`string`)  
- `SendableComponent` / array of components  
- Raw `MessageCreateOptions`  

<br>

### Nickname / rename

```ts
GuildManager.user.rename(member: GuildMember, nickname: string, maxAttempts?: number): Promise<boolean>
```
Renames a member’s server nickname with retry logic.  

- Truncates the nickname to `32 char` if needed.  
- Tries up to `maxAttempts` (3 by default) times, waiting 1s between failed attempts, and 1.5s after a success.  
- Stops right away on a missing permission error, since retrying can't change anything.  
- Returns `true` on success, `false` otherwise and sends an error embed through `Bot.log.error()`.  

<br>

### Bans & membership checks

```ts
GuildManager.user.isBanned(guildId: string, userId: string): Promise<boolean>
```
Checks whether a user is banned from the guild.  
- Returns `true` if the ban exists.  
- Returns `false` if the user is not banned or the guild cannot be resolved. [web:160]  

```ts
GuildManager.user.ban(guildId: string, userId: string, banOptions?: BanOptions): Promise<void>
GuildManager.user.unban(guildId: string, userId: string, reason?: string): Promise<void>
```
Ban and unban a user

<br>

### Voice channel actions

```ts
GuildManager.user.deconnectFromVoice(guildId: string, memberId: string): Promise<void>
GuildManager.user.isInVoice(guildId: string, memberId: string): Promise<boolean>
```
- `deconnectFromVoice` moves a member out of their voice channel.  
- `isInVoice` returns `true` if the member is currently in a voice channel.  

```ts
GuildManager.user.mute(guildId: string, memberId: string, reason?: string): Promise<void>
GuildManager.user.unmute(guildId: string, memberId: string, reason?: string): Promise<void>
GuildManager.user.deafen(guildId: string, memberId: string, reason?: string): Promise<void>
GuildManager.user.undeafen(guildId: string, memberId: string, reason?: string): Promise<void>
```
Server‑mute / server‑deafen, with logging.

<br>

### Timeout

```ts
GuildManager.user.timeout(guildId: string, memberId: string, duration: number, reason?: string): Promise<void>
GuildManager.user.untimeout(guildId: string, memberId: string, reason?: string): Promise<void>
```
Applies or removes a timeout (downtime / mute) on a member for a given duration (milliseconds, 28 days max).  

```ts
await GuildManager.user.timeout(guildId, memberId, Time.minute.MIN_10.toMilliseconds(), "Spam")
```

<details>
  <summary>version 3.2.0 and older</summary>

- `timeout()` passed a timestamp instead of a duration to discord.js, so Discord refused every timeout
- `isInVoice()` took `(memberId, guildId)`
- `rename()` retried on permission errors and reported the failure as an INFO log

</details>

<br>

### Kick

```ts
GuildManager.user.kick(guildId: string, memberId: string, reason?: string): Promise<void>
```
Kicks a member from the guild.  

<br>

### Typical usage

In practice, you:

- Use `GuildManager.user.findInGuild(guild, id)` and `isInGuild(guildId, userId)` when you need to ensure a member is in the server before acting.  
- Use `rename()`, `deconnectFromVoice()`, `mute()`, `deafen()`, `timeout()`, `kick()`, `ban()`, `unban()`, etc. when implementing moderation or admin commands.  

</details>
<details>
  <summary>GuildManager.channel</summary>


## GuildChannelManager

`GuildManager.channel` is the base manager for guild‑based channels. It provides helpers to find, list, and create channels in a guild, with proper logging and error handling.  

### Main/Basic shared methods

- `find(channelId: string): Promise<GuildBasedChannel | null>`  
  Finds a channel by ID anywhere in the bot’s connected guilds, skipping DMs.

- `findInGuild(guildId: string, channelId: string): Promise<GuildBasedChannel | null>`  
  Finds a channel by ID in a specific guild.

- `findAll(guildId: string): GuildBasedChannel[]`  
  Returns all channels in a guild.

- `findByName(guildId: string, name: string): GuildBasedChannel[]`  
  Lists all channels whose name contains the given string (case‑insensitive).

- `create(guildId: string, name: string, option?: Omit<GuildChannelCreateOptions, 'type'>): Promise<...>`  
  Create a channel inside the targeted guild (on the specialized managers : `text`, `voice`, `forum`, `news`, `stage`)

- `delete(channelId: string): Promise<boolean>`  
  Deletes a guild channel. Returns `false` on failure.

This class is not meant to be used directly in most cases; instead, it serves as the base for more specialized channel‑type managers.
You should instead use :

### Specialized class

```ts
GuildManager.channel.any    // Check if it's a guild  channel before sending back an answer
GuildManager.channel.forum  // Check if it's a forum  channel before sending back an answer
GuildManager.channel.news   // Check if it's a news   channel before sending back an answer
GuildManager.channel.stage  // Check if it's a stage  channel before sending back an answer
GuildManager.channel.text   // Check if it's a text   channel before sending back an answer
GuildManager.channel.thread // Check if it's a thread channel before sending back an answer
GuildManager.channel.voice  // Check if it's a voice  channel before sending back an answer
```

`find()` / `findInGuild()` / `findAll()` of a specialized manager only return that exact type : `text.find()` returns a `TextChannel` (not a thread, an announcement or a voice channel), `voice.find()` returns a `VoiceChannel` (not a stage channel). Use `any` to get any guild channel.

`GuildManager.channel.thread` also provides :
```ts
GuildManager.channel.thread.createFromChannel(parentId: string, options: StartThreadOptions): Promise<ThreadChannel>
GuildManager.channel.thread.createFromMessage(message: Message, options: StartThreadOptions): Promise<ThreadChannel>
```
- `createFromChannel()` starts a thread in a text or announcement channel.  
- `createFromMessage()` starts a thread from a guild message.  

<details>
  <summary>version 3.2.0 and older</summary>

- `text.find()` returned any text based channel (threads, announcement, voice text chat) cast as a `TextChannel`, `voice.find()` returned stage channels cast as a `VoiceChannel`
- `delete()` threw on failure instead of returning `false`
- `thread.createFromMessage()` always failed, `thread.createFromChannel()` crashed on voice channels and refused announcement channels

</details>

</details>
<details>
  <summary>GuildManager.invite</summary>

## Invite Manager

`GuildManager.invite` is a helper class for managing Discord invitations (invite links) for guild channels. It centralizes `creating`, `finding`, `listing`, `deleting` and `cleaning up` invites in a clean, type‑safe way with structured options and clear logging.

<br>

### Core behavior

- Uses `GuildManager.channel.any.find(channelId)` to locate the target channel.
- Logs detailed info/errors for each operation, so you can track invite creation, deletion, and listing.  

<br>

### Creating invites

```ts
InviteManager.create(
    channelId: string,
    options: {
        maxAge?: number;
        maxUses?: number;
        reason?: string;
        temporary?: boolean;
    }
): Promise<Invite>
```
Creates a new invite for a channel.  
- `channelId`: ID of the target text/voice channel.  
- `maxAge`: maximum lifetime in seconds (default `86400` = 24h).  
- `maxUses`: maximum number of uses (0 = unlimited).  
- `temporary`: whether the invite is temporary (kicks users on disconnect).  
- `reason`: audit‑log reason.  

Returns the created `Invite` object with `code`, `guild`, and metadata.  

<br>

### Finding invites

```ts
InviteManager.find(codeOrUrl: string): Promise<Invite | null>
```
Finds an invite by its code (`abc123`) or its url (`discord.gg/abc123`, `https://discord.com/invite/abc123`).  
- Returns `null` and logs an error if the invite doesn't exist.  

<br>

### Deleting invites

```ts
InviteManager.delete(invite: Invite): Promise<boolean>
InviteManager.delete(codeOrUrl: string): Promise<boolean>
```
Deletes an existing invite, from the `Invite` itself or its code / url.  
- Uses `invite.delete()` and returns `true` on success, `false` on failure (or when the code is not found).  
- Logs deletion both on success and error.  
- The bot needs the Manage Guild or Manage Channel permission.  

<br>

### Listing invites

```ts
InviteManager.list(guildId: string): Promise<Invite[]>
```
Fetches all invites for a guild.  
- Resolves the guild via `GuildManager.find(guildId)`.  
- Throws an error if the guild or invites cannot be fetched.  

<br>

### Cleaning old invites

```ts
InviteManager.isOld(invite: Invite, excludedCodes?: string[], maxAgeMs?: number): boolean
InviteManager.cleanup(guildId: string, excludedCodes?: string[], maxAgeMs?: number): Promise<number>
```
- `isOld()` → `true` if the invite is older than `maxAgeMs` (1 hour by default). Permanent invites (`maxAge = 0`) and `excludedCodes` are never old.  
- `cleanup()` → deletes every old invite of the guild and returns the number of deleted invites (`0` on error).  

```ts
// Delete the invites older than 1 day, except the official one
await GuildManager.invite.cleanup(guildId, ["official-code"], Time.day.DAY_01.toMilliseconds())
```

<details>
  <summary>version 3.2.0 and older</summary>

- `find()`, `delete(code)`, `isOld()` and `cleanup()` didn't exist

</details>

<br>

### Typical usage

In practice, you:

- Use `create(channelId, options)` when you want to generate a one‑off or controlled‑use invite link (e.g. for a voice session or event).  
- Use `find(code)` / `list(guildId)` to inspect or audit existing invites.  
- Use `delete(invite)` / `delete(code)` to revoke an invite programmatically.  
- Use `cleanup(guildId)` to periodically remove old temporary invites.  

This manager gives you a simple, consistent API for invite‑related tasks without reaching into raw Discord.js invites.  

</details>

<br>

# UserManager

<details>
  <summary>UserManager</summary>

## User Manager

`UserManager` is a helper layer on top of Discord’s user and guild‑member APIs. It centralizes finding users/guild members, checking membership, and sending DMs in a consistent way across your bot.
`UserManager` → focused on **global users** (DMs, user lookup).  

<br>

### User & member lookup

```ts
UserManager.find(userId: string): Promise<User | null>
```
Fetches a `User` from Discord, preferring the cache if available.  
- Uses `Bot.client.users.cache.get(userId)` first.  
- Falls back to `Bot.client.users.fetch(userId)` on cache miss.  
- Returns `null` and logs an error if the user cannot be found. [web:148][web:149]  

```ts
UserManager.findInGuild(guild: string | Guild, memberId: string): Promise<GuildMember | null>
```
Fetches a `GuildMember` from a specific guild.  
- Use cache first, then fallback on fetch if needed
- Returns `null` and logs an error if the member cannot be found.  

```ts
UserManager.isInGuild(guildId: string, userId: string): Promise<boolean>
```
Checks whether a user is still a member of a given guild.  
- Returns `false` if the guild is not available or the member is unknown, otherwise `true`.  

<br>

### Sending DMs

```ts
UserManager.send(
    user_id_or_user: string | User | GuildMember,
    content_or_component_or_options: string | SendableComponent | SendableComponent[] | MessageCreateOptions,
    component?: SendableComponent | SendableComponent[]
): Promise<Message>

UserManager.send(user, "Things are working great !")
UserManager.send(user, "Title", EmbedManager.success("Things are working great !"))
UserManager.send(user, EmbedManager.success("Things are working great !"))
```
Sends a DM to a user or guild member with the same flexible signature as `Bot.message.send()` but over DM:

- Accepts:
  - Plain `string`  
  - Single / array of `SendableComponent`  
  - Raw `MessageCreateOptions`  

<details>
  <summary>version 3.2.0 and older</summary>

- An array of `SendableComponent` was sent as raw `MessageCreateOptions`, so the DM failed

</details>

<br>

### Typical usage

In practice, you:

- Use `UserManager.find(id)` when you just need a `User` object (e.g. before sending a DM).  
- Use `findInGuild(guild, id)` when you need a `GuildMember` for permissions, roles, or server‑specific logic.  
- Use `isInGuild(guildId, userId)` when you need to confirm if a user is still in a server.  
- Use `UserManager.send(...)` whenever you want to send a DM in a style consistent with the rest of the framework (`string`, `SendableComponent`, or raw options).  

</details>

<br>

# OtherManager

<details>
  <summary>CacheManager</summary>

## Cache Manager

`CacheManager` is a filesystem‑based persistence helper for your bot, using a `.utilscache` directory to store simple JSON files per “cache ID”. It’s a lightweight way to keep data across restarts without a full database.

<br>

### Core behavior

- Stores each cache as a separate `.json` file under `./.utilscache/<clean_cache_id>.json`.  
- Uses `FileManager` under the hood to read/write JSON and manage the cache directory.  
- Accepts any JSON‑serializable data and returns `false` on error instead of throwing.  

<br>

### Directory & file naming

- The base directory is `./.<utilscache>` by default.  

<details>
  <summary>version 2.2.1 and older</summary>

- Cache directory is named `.simplediscordbotcache`
- If `Bot.config.botName` is set, the folder becomes `./.<botname>cache` with special characters normalized.  

</details>

<br>

### Cache lifecycle methods

```ts
CacheManager.createCache(cache_id: string, initialData: any = {}): Promise<boolean>
```
Creates a new cache file with the given `cache_id` and `initialData`.  
- Returns `false` if the `cache_id` is invalid or the write fails.  

```ts
CacheManager.getOrCreateCache<T>(cache_id: string, default_data: T): Promise<T | false>
```
Returns the existing JSON for that `cache_id`, or creates a new cache with `default_data` if it doesn’t exist.  
- Useful for “config‑like” or state stores that need sensible defaults.  

```ts
CacheManager.readCache<T>(cache_id: string): Promise<T | false>
```
Reads the existing JSON file for the given `cache_id` and returns its parsed content (cast), or `false` if the file is missing or invalid.  

```ts
CacheManager.writeCache(cache_id: string, data: any): Promise<boolean>
```
Overwrites the entire cache file with the new `data`.  
- Returns `true` on success, `false` on error or invalid `cache_id`.  

<br>

### Fine‑grained cache operations

```ts
CacheManager.updateCacheProperty(
    cache_id: string,
    property: { key: string; value: any }
): Promise<boolean>
```
- Reads the cache, sets `cache[key] = value`, and writes back the updated object.  
- Returns `false` if the cache cannot be read or written.  

```ts
CacheManager.resetCache(cache_id: string): Promise<boolean>
```
Empties the cache by replacing its content with `{}` (an empty object).  

```ts
CacheManager.deleteCache(cache_id: string): Promise<boolean>
```
Deletes the cache file from disk.  
- Returns `true` if the file existed and was removed, `false` otherwise.  

<br>

### Global cache management

```ts
CacheManager.listCaches(): Promise<string[] | false>
```
Lists all existing `.json` cache files in the cache directory, returning an array of filenames (without `.json` extension), or `false` on error.  

```ts
CacheManager.clearAllCaches(): Promise<boolean>
```
Deletes all cache files in the directory.  
- Returns `true` if all deletions succeed, `false` as soon as one fails.  

<br>

### Typical usage

In practice, you typically:

1. Use `getOrCreateCache()` for settings or state that should survive restarts.  
2. Use `readCache()` / `writeCache()` for manual loads/saves of structured data.  
3. Use `updateCacheProperty()` for single‑field updates when you want to keep the rest of the cache unchanged.  
4. Use `resetCache()` / `deleteCache()` / `clearAllCaches()` for cleanup or resetting user‑specific or temporary data.  

This gives you a simple, file‑based caching layer that integrates cleanly with the rest of the framework.  

</details>
<details>
  <summary>FileManager</summary>

## File Manager

`FileManager` is a lightweight filesystem helper designed for your Discord bot, built on top of Node’s `fs/promises` and `path`. It focuses on JSON‑based persistence and directory/navigation operations.

<br>

### Core behavior

- Uses `fs.access`, `fs.readFile`, `fs.writeFile`, `fs.unlink`, and `fs.readdir` under the hood to inspect, read, write, and delete files.  

<br>

### File existence & deletion

```ts
FileManager.fileExists(filePath: string): Promise<boolean>
```
Checks whether a file exists at `filePath`.  
- Returns `true` if the file exists, `false` if it does not or an access error occurs.  

```ts
FileManager.deleteFile(filePath: string): Promise<boolean>
```
Deletes the file at `filePath`.  
- Logs a warning if the file does not exist.  
- Returns `true` on success, `false` on failure.  

<br>

### JSON file operations

```ts
FileManager.readJsonFile<T>(filePath: string): Promise<T | false>
```
Reads a JSON file and returns its parsed content as type `T`, or `false` on error (file not found, invalid JSON, etc.).  

```ts
FileManager.writeJsonFile(
    directoryPath: string,
    filename: string,
    data: any
): Promise<boolean>
```
<details>
  <summary>version 2.2.1 and older</summary>

```ts
FileManager.writeJsonFile(
    directoryPath: string,
    filename: string,
    data: any,
    sendErrorToErrorChannel?: boolean
): Promise<boolean>
```

Where :
- If `sendErrorToErrorChannel === true`, logs the error as an embed via `Bot.log.info(EmbedManager.error(...))`; otherwise, uses plain `Log.error`.  


</details>

Saves `data` as a JSON file:

- Creates the target directory recursively with `fs.mkdir(..., { recursive: true })`.  
- Appends `.json` to the filename if not present.  
- Serializes `data` with `JSON.stringify(..., null, 2)` for human‑readable output.  
- Returns `true` on success, `false` on failure.  

<br>

### Directory & file listing

```ts
FileManager.listDirectories(directoryPath: string): Promise<string[] | false>
```
Lists all **subdirectories** inside `directoryPath`, returning their names as an array, or `false` on error.  

```ts
FileManager.listJsonFiles(directoryPath: string): Promise<string[] | false>
```
Lists all files with the `.json` extension in `directoryPath`, returning their filenames (e.g. `["config.json", "users.json"]`), or `false` on error.  

```ts
FileManager.listFiles(directoryPath: string, extension: string): Promise<string[] | false>
```
Lists all files matching the given `extension` (with or without leading `.`) in `directoryPath`.  
- Returns `false` if the path or extension is invalid.  

<br>

### Typical usage

In practice, you:

- Use `fileExists()` before trying to read or delete a file.  
- Use `readJsonFile()` / `writeJsonFile()` for structured data (configs, caches, etc.).  
- Use `listJsonFiles()` / `listDirectories()` when you need to discover or iterate over files/dirs (e.g. dynamic command loading, cache‑sweeping).  
- Call `deleteFile()` only when you intentionally want to remove a file from disk.  

`FileManager` acts as the low‑level filesystem layer that `CacheManager` rely on.  

</details>