## Utility Functions Reference

This section documents the miscellaneous helper functions provided by **LibSFUtils**. These utilities simplify common Lua tasks, provide safer function invocation, assist with argument handling, formatting, addon metadata, chat output, and several ESO-specific conveniences.

---

## Argument Utilities

### `iter_args(...)`

Creates an iterator for a variable argument list without requiring Lua 5.2's `table.pack()`.

Unlike iterating over a temporary table directly, the iterator returns the current argument index, the argument value, and the total number of arguments on each iteration.

#### Syntax

```lua
for index, value, total in sfutil.iter_args(...) do
    ...
end
```

#### Parameters

| Parameter | Description |
|----------|-------------|
| `...` | Any number of arguments. |

#### Returns

An iterator function returning:

| Return | Description |
|---------|-------------|
| `index` | Current argument index. |
| `value` | Current argument value. |
| `total` | Total number of arguments originally supplied. |

#### Example

```lua
for i, value, total in sfutil.iter_args("a", 5, true) do
    d(i, value, total)
end
```

Output

```
1    a      3
2    5      3
3    true   3
```

---

## Function Utilities

### `closure(callback, tblself, ...)`

Creates a closure that binds a callback function to a specific `self` table and optionally pre-binds one or more leading arguments.

The returned function behaves like a partially applied function. When it is called, the bound arguments are supplied first, followed by any arguments passed to the returned function.

This is useful for:

- Registering callbacks that require a specific object as `self`.
- Creating event handlers with preconfigured arguments.
- Implementing partial function application.

#### Syntax

```lua
local fn = sfutil.closure(callback, tblself, ...)
```

#### Parameters

| Parameter | Description |
|-----------|-------------|
| `callback` | Function to invoke when the closure is called. |
| `tblself` | Table passed as the first argument to `callback`. May be `nil` for normal functions. |
| `...` | Optional arguments to bind to the callback. These are inserted before the arguments supplied when the returned function is called. |

#### Returns

A function that calls:

```lua
callback(tblself, boundArgs..., runtimeArgs...)
```

#### Examples

#### Bind only `self`

```lua
local update = sfutil.closure(MyObject.Update, MyObject)

update(10, 20)
```

Equivalent to:

```lua
MyObject.Update(MyObject, 10, 20)
```

---

#### Bind `self` and leading arguments

```lua
local addFive = sfutil.closure(MyObject.AddValue, MyObject, 5)

addFive(10)
```

Equivalent to:

```lua
MyObject.AddValue(MyObject, 5, 10)
```

---

#### Bind a normal function

`tblself` may be `nil` when binding a regular function.

```lua
local greet = sfutil.closure(print, nil, "Hello")

greet("World")
```

Equivalent to:

```lua
print("Hello", "World")
```

#### Notes

- Bound arguments are supplied before any arguments provided when the returned function is invoked.
- The callback is not executed until the returned function is called.
- This function provides a simple form of **partial application**, allowing commonly used arguments to be fixed in advance.
- Intended for Lua 5.1 compatibility and does not require `table.pack()`.

---

## Safe Function Calls

### `safeCall10(fn, ...)`

Executes a function inside `pcall()` and safely returns up to ten return values without creating a temporary table.

This version minimizes memory allocations and is useful for frequently called functions.

#### Syntax

```lua
local ok, result1, result2 = sfutil.safeCall10(fn, ...)
```

#### Returns

| Return | Description |
|---------|-------------|
| `ok` | `true` if the call succeeded. |
| remaining | Up to ten return values from the function. |

On failure

```lua
false, errorMessage
```

#### Example

```lua
local ok, value = sfutil.safeCall10(MyFunction)
```

---

### `safeCall(fn, ...)`

Executes a function safely using `pcall()`.

Unlike `safeCall10()`, this version preserves every return value by storing them temporarily in a table.

#### Syntax

```lua
local ok, ... = sfutil.safeCall(fn, ...)
```

#### Returns

| Return | Description |
|---------|-------------|
| `ok` | Success flag. |
| remaining | All values returned by the function. |

#### Example

```lua
local ok, a, b, c, d = sfutil.safeCall(MyFunction)
```

---

## Boolean Utilities

### `bool2str(bool)`

Converts a boolean value into `"true"` or `"false"`.

#### Example

```lua
sfutil.bool2str(true)
```

Returns

```
true
```

---

### `str2bool(str)`

Converts a string representation into a boolean.

Accepted true values:

- `"true"`
- `"1"`

Everything else returns `false`.

#### Example

```lua
sfutil.str2bool("true")
```

Returns

```lua
true
```

---

### `isTrue(value)`

Performs a stricter boolean test than Lua's built-in truthiness.

Returns `true` only for the following values:

- `true`
- `"true"`
- `1`
- `"1"`

Everything else returns `false`.

#### Example

```lua
sfutil.isTrue("1")
```

Returns

```lua
true
```

---

# Default Value Utilities

### `nilDefault(value, default)`

Returns `default` only if `value` is `nil`.

Unlike Lua's `or` operator, `false` is preserved.

#### Example

```lua
local enabled = sfutil.nilDefault(saved.enabled, false)
```

---

### `nilDefaultStr(value, default)`

Returns `default` if the value is either:

- `nil`
- an empty string

#### Example

```lua
local name = sfutil.nilDefaultStr(userName, "Unknown")
```

---

## Addon Metadata

### `addonMeta(namespace, addonName)`

Creates or populates a table containing information about the current addon and player.

### Collected Fields

| Field | Description |
|-------|-------------|
| `addonName` | Addon name. |
| `server` | Current world/server name. |
| `account` | Account display name. |
| `charId` | Character ID. |
| `charName` | Character name. |
| `fmtCharName` | Formatted character name. |
| `API` | Current ESO API version. |

#### Example

```lua
local meta = sfutil.addonMeta("MyAddon")
```

---

## Time Utilities

### `secondsToClock(seconds)`

Converts a number of seconds into an `HH:MM:SS` string.

#### Example

```lua
sfutil.secondsToClock(3665)
```

Returns

```
01:01:05
```

---

## System Chat Utilities

### `initSystemMsgPrefix(addonName[, color])`

Creates a colored prefix suitable for addon chat messages.

### Example

```lua
local prefix = sfutil.initSystemMsgPrefix("MyAddon")
```

Produces something similar to

```
[MyAddon]
```

with color formatting applied.

---

### `systemMsg(prefix, text[, color])`

Displays a colored message in the ESO system chat.

#### Example

```lua
sfutil.systemMsg(prefix, "Settings loaded.")
```

---

## `addonChatter`

`addonChatter` is a lightweight helper object that manages normal and debug output in ESO chat.

It automatically applies colors and prefixes to messages.

---

### Creating an Instance

```lua
local chat = sfutil.addonChatter:New("MyAddon")
```

---

### Normal Messages

```lua
chat:systemMessage("Addon initialized.")
```

---

### Debug Messages

Enable debugging

```lua
chat:enableDebug()
```

Disable debugging

```lua
chat:disableDebug()
```

Toggle debugging

```lua
chat:toggleDebug()
```

Print a debug message

```lua
chat:debugMsg("Loaded profile.")
```

---

### Debug State

#### `isDebugEnabled()`

Returns

```lua
true
```

or

```lua
false
```

---

#### `getDebugState()`

Returns the string

```
true
```

or

```
false
```

---

### Changing Colors

```lua
chat:setNormalColor(sfutil.hex.white)

chat:setDebugColor(sfutil.hex.orange)
```

---

### Slash Command Help

#### `slashHelp(title, commands)`

Displays a formatted list of slash commands.

Example

```lua
chat:slashHelp("Commands", {
    {"/my reload", "Reload settings"},
    {"/my reset", "Reset profile"},
})
```

Produces

```
Commands

/my reload = Reload settings
/my reset  = Reset profile
```

---

## Summary

These utility functions provide convenient wrappers around many common Lua and ESO programming tasks, including:

- Safe function invocation
- Argument iteration
- Closure creation
- Function wrapping
- Boolean conversion
- Default value handling
- Addon metadata collection
- Time formatting
- System chat output
- Debug message management

They are intended to reduce boilerplate while providing consistent behavior throughout an addon.