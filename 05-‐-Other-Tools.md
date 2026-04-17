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
</details>
<details>
    <summary>SimpleMutex</summary>
</details>
<details>
    <summary>DiscordRegex</summary>
</details>
<details>
    <summary>SimpleColor</summary>
</details>

# Specific Framework tools you probably will never use

<details>
    <summary>BotEnv</summary>
</details>
<details>
    <summary>SimpleDiscordBotInfo</summary>
</details>