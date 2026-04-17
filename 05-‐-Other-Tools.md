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