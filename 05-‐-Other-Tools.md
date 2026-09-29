# Utility Tools
> Tools you might need

<details>
    <summary>Time</summary>

## Time

 This class comes from the [@spatulox/utils Time](https://github.com/spatulox-discord/utils/wiki/03-%E2%80%90-Time) package

<details>
    <summary>version 2.2.1 and older</summary>

- This class work the same way, but is not part of the @spatulox/utils package

</details>

### In short

- Use `Time.second.SEC_10`, `Time.minute.MIN_05`, `Time.hour.HOUR_01`, `Time.day.DAY_07`, etc., instead of `10000`, `300000`, `3600000`, `604800000`.  
- Call `.toMilliseconds()` when an API expects a number‑of‑milliseconds argument.  
- Use `Time.DAY` / `Time.NIGHT` for simple day‑based feature toggles or UI variations.  

</details>
<details>
    <summary>Log</summary>

## Log
 This class comes from the [@spatulox/utils Log](https://github.com/spatulox-discord/utils/wiki/04-%E2%80%90-Log) package

<details>
    <summary>version 2.2.1 and older</summary>

- This class work the same way, but is not part of the @spatulox/utils package

</details>

### In short

- Use `Log.info()` for routine operations (channel created, command ran, DM sent, etc.).  
- Use `Log.warn()` for edge cases or soft failures.  
- Use `Log.error()` for actual errors and crash traces.  
- Use `Log.debug()` during development for detailed traces.  
- Use `Log.table()` to inspect lists of configuration, cached data, or command statistics.  

This gives you a clean, unified way to log across the entire framework without repeating timestamp or prefix formatting.  

</details>
<details>
    <summary>SimpleMutex</summary>

## Simple Mutex

 This class comes from the [@spatulox/utils SimpleMutex](https://github.com/spatulox-discord/utils/wiki/05-%E2%80%90-SimpleMutex) package

<details>
    <summary>version 2.2.1 and older</summary>

- This class work the same way, but is not part of the @spatulox/utils package

</details>

### In short

- Create one `SimpleMutex` instance per shared resource (e.g. per config file, per guild cache, etc.).  
- Wrap the critical section like this:

```ts
const mutex = new SimpleMutex();

await mutex.lock();
try {
    // Do something that must not run in parallel
    await heavyOperation();
} finally {
    mutex.unlock();
}
```

</details>
<details>
    <summary>DiscordRegex</summary>

## Discord Regex

`DiscordRegex` is a utility class that provides reusable regular expressions for validating and parsing common Discord entities like `IDs`, `mentions`, `usernames`, and `URLs`. It’s meant to clean up any string‑processing logic that deals with user input or `raw Discord content`.

<br>

### Core behavior

- Exposes a set of static `RegExp` patterns tailored to Discord’s format quirks (mentions, IDs, invites, emojis, etc.).  
- Includes helper methods to test input against these patterns without manually calling `regex.test(...)`.  
- Provides `listAll()` so you can inspect or debug which regexes exist and how they look.  

<br>

### Main regex patterns

- `USER_REGEX`, `CHANNEL_REGEX`, `ROLE_REGEX`  
  Match ping‑style mentions like `<@123456789012345678>`, `<@!123456789012345678>`, `<@&123456789012345678>`, `<#123456789012345678>` and similar structures.  

- `BOT_REGEX` (deprecated)  
  Same as `USER_REGEX` : a bot mention can't be told apart from a user mention.  

- `DISCORD_PING_REGEX`  
  Combines user, bot, and role ping patterns into one “any‑ping” matcher.  

- `DISCORD_MENTION_REGEX`  
  Combines pings with channel mentions, so you can check if a string contains any Discord‑style mention.  

- `SNOWFLAKE`, `USER_ID`, `CHANNEL_ID`, `GUILD_ID`, `BOT_ID`  
  Validate numeric snowflake IDs (17 to 20 digits). They are all the same regex : the length of an ID says nothing about its type.  

- `USERNAME` / `USERNAME_DISCRIM`  
  Match Discord usernames (letters, digits, `_` and `.`, 2 to 32 characters) and legacy `name#0000`‑style tags.  

- `CHANNEL_MENTION`, `USER_MENTION`, `ROLE_MENTION`  
  Validate exact‑format mentions and optionally extract the numeric ID via groups.  

- `INVITE`  
  Matches Discord invite URLs like `discord.gg/XXXX`, `discord.com/invite/XXXX` or `discordapp.com/invite/XXXX`, with or without `https://`.  

- `DISCORD_URL`  
  Matches URLs on a Discord domain (`discord.com`, `discord.gg`, `discordapp.com`, `cdn.discordapp.com`, `discord.media`…).  

- `EMOJI`  
  Matches custom Discord emojis (`<:name:id>`, `<a:name:id>`) and any unicode emoji, skin tones, combined emojis and flags included.  

<br>

### Helper methods

```ts
DiscordRegex.isDiscordId(id: string): boolean
```
Checks whether a string is a valid Discord ID (17 to 20 digits snowflake).  

```ts
DiscordRegex.isUserMention(mention: string): boolean
```
Check if a string is a user mention. `isBotMention()` is deprecated and does the same thing, as does `isDiscordIdType()` for `isDiscordId()`.  

```ts
DiscordRegex.isUsername(username: string): boolean
```
Checks if a string matches the Discord username format.  

```ts
DiscordRegex.isAnyMention(text: string): boolean
```
Returns `true` if the text contains any Discord mention (user, role, channel, or bot).  

```ts
DiscordRegex.isDiscordUrl(url: string): boolean
```
Returns `true` if the string is a URL on a Discord domain, or an invite link.  

```ts
DiscordRegex.listAll(): Record<string, RegExp | string>
```
Returns an object listing all built‑in regexes and constants, useful for debugging or exporting.  

<br>

### Typical usage

In practice, you:

- Use `DiscordRegex` when validating command arguments (is this a valid ID? mention? invite URL?).  
- Call methods like `isDiscordId`, `isAnyMention`, or `isDiscordUrl` instead of writing raw regex tests.  
- Optionally inspect patterns via `listAll()` during development or troubleshooting.  

This keeps your code clean and avoids spreading Discord‑specific regex logic across multiple files.  

<details>
  <summary>version 3.2.0 and older</summary>

- IDs and mentions only accepted 18 or 19 digits (hardcoded per type, and inconsistent between `CHANNEL_REGEX` and `CHANNEL_MENTION`), and a bot mention was supposed to have 19 digits
- `INVITE` never matched a real invite (`discord.gg/XXXX`), and `isDiscordUrl()` returned `true` for any URL
- `USERNAME` didn't accept dots, `EMOJI` only covered some unicode ranges
- `SNOWFLAKE` and `DISCORD_URL` didn't exist

</details>

</details>
<details>
    <summary>SimpleColor</summary>

## Simple Color

`SimpleColor` is an enum that defines a set of named, Discord‑compatible colors as integer values. It’s intended to be used wherever you need a quick, semantic color for embeds, roles, or UI elements without hardcoding hex/RGB values.

<br>

### Core behavior

- Combines basic web‑style color names (black, white, red, green, blue, yellow, etc.) with a small set of custom “brand” colors like `youtube`, `minecraft`, and `default`.  
- Uses Discord’s RGB‑as‑integer encoding (e.g. `0xRRGGBB`) so these values can be passed directly to `embed.setColor()` or role color settings.  
- Includes `transparent` as a special string value for embeds/containers that should not have a color accent.  
   - The `transparent` should by handle manually when using it

<br>

### Notable values

- `error`: bright red, suitable for error embeds or “danger” indicators.  
- `success`, `lime`, `green`, `minecraft`: green‑ish tones for success / ok / permission‑related embeds.  
- `default`: the framework’s neutral accent color (blue one)

<br>

### Typical usage

In practice, you:

- Use `SimpleColor.red`, `SimpleColor.green`, `SimpleColor.error`, etc., instead of raw integers like `0xFF0000` in your embeds, components, or embed managers.  
- Pass `SimpleColor.transparent` to `EmbedManager.create()` / `ComponentManager.create()` (or their `color` option) when you want no color accent. It is a string, so it can't be given to `EmbedBuilder.setColor()` / `ContainerBuilder.setAccentColor()` directly.  
- Configure `Bot.config.defaultSimpleColor` to one of these values so the framework has a default accent for auto‑generated messages.  

This enum keeps your color scheme consistent and easy to change in one place, while still feeling close to standard web color names.  

</details>

# Specific Framework tools you probably will never use

<details>
    <summary>BotEnv</summary>

## BotEnv (Environment helper)

`BotEnv` is a small, read‑only utility that centralizes access to your bot’s critical environment variables. It prevents tokens and client IDs from being scattered around the codebase and adds basic validation where appropriate.

<br>

### What it does

- Loads sensitive values from `process.env` in a typed, safe way, throwing errors if they are missing or malformed.  
- Exposes a minimal interface so you can import `BotEnv` anywhere instead of directly touching `process.env`.  

<br>

### Exposed properties

```ts
BotEnv.token: string
```
Returns the Discord bot token from `DISCORD_BOT_TOKEN`.  
- Throws if the environment variable is missing.  

```ts
BotEnv.dev: boolean
```
Indicates whether the bot is running in development mode, based on `DISCORD_BOT_DEV` : `true` only for `true` or `1` (case insensitive), the same rule as the `dim` CLI.  

<details>
  <summary>version 3.2.0 and older</summary>

- `true` as soon as `DISCORD_BOT_DEV` was defined, even with `false` or `0`

</details>

</details>
<details>
    <summary>SimpleDiscordBotInfo</summary>

## Simple Discord Bot Info

`SimpleDiscordBotInfo` is a small, static object that exposes basic metadata from simepldiscordbot project’s `package.json` file. It centralizes basic package information so you can use it anywhere.

<br>

### What it exposes

- `name` → the package name (`pkg.name`)  
- `version` → the current version string (`pkg.version`)  
- `author` → package author/maintainer (`pkg.author`)  
- `description` → short description of the bot (`pkg.description`)  
- `license` → software license identifier (`pkg.license`)  

<br>

### Typical usage

In practice, you:
- Why would you use it lol ?

This keeps package‑level metadata easily accessible and consistent across the framework.  

</details>