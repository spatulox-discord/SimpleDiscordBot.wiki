# Overview

# Utility Tools
> Tools you might need

<details>
    <summary>Time</summary>

## Time Utilities

`Time` is a simple, typed time‑unit helper that exposes reusable constants for delays, timeouts, and durations in milliseconds, seconds, minutes, hours, and days. It’s designed to avoid magic numbers in things like `setTimeout`, credit‑systems, bans, or cooldowns.

### Core class

```ts
class UnitTime {
    constructor(private val: number) {}

    toMilliseconds(): number { return this.val }
    toSeconds(): number { return this.val / 1000 }
    toMinutes(): number { return this.val / (60 * 1000) }
    toHours(): number { return this.val / (60 * 60 * 1000) }
    toDays(): number { return this.val / (24 * 60 * 60 * 1000) }

    toString(): string { return this.val.toString() }
    valueOf(): number { return this.val }
    value(): number { return this.val }
}
```

- Wraps a timestamp/duration in milliseconds.  
- Lets you call `.toSeconds()`, `.toMinutes()`, etc., for human‑readable conversions.  

### Predefined constants

`Time` exports bundles of typed units:

```ts
export const Time = {
    milisecond: Milliseconds,
    second: Seconds,
    minute: Minutes,
    hour: Hours,
    day: Days,

    get DAY() { /* ... */ },
    get NIGHT() { /* ... */ }
}
```

For example:

- `Time.minute.MIN_05.toMilliseconds()` → `300000` (5 minutes)  
- `Time.hour.HOUR_01.toSeconds()` → `3600` (1 hour)  
- `Time.day.DAY_03.toMilliseconds()` → `3 × 86400000` (3 days)  

These are useful when you need to pass a duration into:

- `setTimeout`, `setInterval` variants.  
- Any other API expecting a millisecond‑based duration.  

### Day / Night helper

`Time.DAY` / `Time.NIGHT` are simple helpers based on the current hour (local time):

- `Time.DAY` → `true` if the hour is between 7 and 22.  
- `Time.NIGHT` → the opposite of `Time.DAY`.  

They’re intended for basic time‑based logic (e.g. different messages, behaviors, or cooldowns depending on whether it’s “day” or “night”), without requiring a full‑fledged calendar library.  

### Typical usage

In practice, you:

- Use `Time.second.SEC_10`, `Time.minute.MIN_05`, `Time.hour.HOUR_01`, `Time.day.DAY_07`, etc., instead of `10000`, `300000`, `3600000`, `604800000`.  
- Call `.toMilliseconds()` when an API expects a number‑of‑milliseconds argument.  
- Use `Time.DAY` / `Time.NIGHT` for simple day‑based feature toggles or UI variations.  

</details>
<details>
    <summary>Log</summary>

## Log

`Log` is a simple, centralized logging helper for your bot. It wraps Node’s `console` methods with a consistent timestamped prefix and a few helper methods for structured output.<br>
This is the class used for the Bot.log.xxx().<br>
This class **doesn't** send message to discord

<br>

### Core behavior

- Always prepends a formatted prefix like `[2026‑04‑17 - 15:12:34] [LEVEL]` to every message.  
- Uses `console.info` / `warn` / `error` / `debug` under the hood, so log output integrates naturally with terminal or file‑based loggers.  

<br>

### Methods

```ts
Log.info(message: string): void
```
Logs an informational message with level `INFO`.  

```ts
Log.warn(message: string): void
```
Logs a warning‑level message. Typically used for recoverable or unexpected situations.  

```ts
Log.error(message: string): void
```
Logs an error‑level message, for failures and crash‑like situations.  

```ts
Log.debug(message: string): void
```
Logs a debug‑level message, useful for verbose development‑time diagnostics.  

```ts
Log.table(data: Record<string, any>[]): void
```
Logs an array of plain objects as a table, with a `TABLE`‑level prefix.  
- Uses `console.table(data)` internally for a nicely formatted grid.  

<br>

### Typical usage

In practice, you:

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

`SimpleMutex` is a lightweight, in‑memory mutex implementation for protecting critical sections in your bot. It ensures that only one async operation can “own” the mutex at a time, with others waiting in a queue.

<br>

### Core behavior
- Implements classic `lock()` / `unlock()` semantics but fully async‑friendly (returns `Promise<void>`).  

<br>

### Methods

```ts
async lock(): Promise<void>
```
Tries to acquire the mutex:

- If the mutex is free, it is immediately locked and the promise resolves synchronously.  
- If already locked, returns a promise that will be resolved only when a future `unlock()` call releases it (FIFO queue behavior).  

Useful around operations that must not run concurrently (e.g. writing a shared config file, updating a cache, or doing a long‑running expensive task).

```ts
unlock(): void
```
Releases the mutex:

- If there are pending waiters in the queue, it resolves the next one (`queue.shift()`).  
- If the queue is empty, it sets `_locked = false` and the mutex becomes free.  

Always call `unlock()` inside a `finally` block or after the critical section, even if an error occurs.

```ts
locked: boolean
```
A read‑only property that returns whether the mutex is currently held.

<br>

### Typical usage

In practice, you typically:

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

This simple pattern prevents race conditions on sensitive operations without introducing an external dependency.  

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

- `USER_REGEX`, `BOT_REGEX`, `CHANNEL_REGEX`, `ROLE_REGEX`  
  Match ping‑style mentions like `<@123456789012345678>`, `<@&123456789012345678>`, `<#123456789012345678>` and similar structures.  

- `DISCORD_PING_REGEX`  
  Combines user, bot, and role ping patterns into one “any‑ping” matcher.  

- `DISCORD_MENTION_REGEX`  
  Combines pings with channel mentions, so you can check if a string contains any Discord‑style mention.  

- `USER_ID`, `CHANNEL_ID`, `GUILD_ID`, `BOT_ID`  
  Validate numeric snowflake IDs of expected length (18 or 19 digits).  

- `USERNAME` / `USERNAME_DISCRIM`  
  Match Discord usernames (and legacy `name#0000`‑style tags).  

- `CHANNEL_MENTION`, `USER_MENTION`, `ROLE_MENTION`  
  Validate exact‑format mentions and optionally extract the numeric ID via groups.  

- `INVITE`  
  Matches Discord invite URLs like `discord.gg/XXXX` or `discordapp.com/invite/XXXX`.  

- `EMOJI`  
  Matches custom Discord emojis (`<a:name:id>`) and a broad range of common Unicode emoji characters.  

<br>

### Helper methods

```ts
DiscordRegex.isDiscordId(id: string): boolean
```
Checks whether a string is a valid Discord ID (user, channel, or guild).  

```ts
DiscordRegex.isBotMention(mention: string): boolean
DiscordRegex.isUserMention(mention: string): boolean
```
Check if a string is a bot‑ or user‑mention, respectively.  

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
Returns `true` if the string looks like a Discord‑related URL (any `http(s)://` or `discord.gg/...`‑style link).  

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
- Pass `SimpleColor.transparent` to `ContainerBuilder.setAccentColor()` or `EmbedBuilder.setColor()` when you want no color accent.  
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
Indicates whether the bot is running in development mode, based on the presence of `DISCORD_BOT_DEV` (true if set, false otherwise).  

<br>

### Typical usage

In practice, you:

- Import `BotEnv` and use `BotEnv.token` when booting the Discord client: `new Client({ ... }).login(BotEnv.token)`.  
- Use `BotEnv.dev` to enable or disable dev‑only features or logging levels.  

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