# Originally TehRealSal's library, continued under Team Springs wing.

## Documentation written by Gemini AI LLM 


# Custom HUD Library for SRB2

The Custom HUD Library is designed to help modders create and manage HUD (Heads-Up Display) elements in SRB2. Its primary goal is to resolve conflicts that often arise when multiple mods try to modify the same HUD items, allowing for smoother integration and more creative control over your game's interface.

**Key Features:**
*   **Conflict Resolution:** Helps manage and prioritize different versions of HUD items from various mods.
*   **Custom HUD Items:** Easily create entirely new HUD elements.
*   **Overwrite Existing HUD:** Replace or modify the drawing functions of SRB2's default HUD items.
*   **Centralized Control:** Provides a unified system for enabling, disabling, and checking the status of HUD elements.

---

## 1. Getting Started with HUD Items

The library's core revolves around defining and managing "HUD items." A HUD item is essentially a named element on the screen (like "rings", "time", or a custom element you define).

### `customhud.SetupItem(itemName, modName, itemFunc, [hook, drawlayer, modPriority])`

This is the most important function for modders. It allows you to:
1.  **Create a brand new custom HUD item.**
2.  **Replace the drawing function for an existing HUD item.**
3.  **Switch an HUD item to use a different mod's version.**

*   `itemName` (string): The unique name of your HUD item. This can be one of SRB2's [default HUD items](https://wiki.srb2.org/wiki/Lua/Functions#Togglable_HUD_items) (e.g., `"rings"`, `"time"`) or a new name for your custom element (e.g., `"myCustomHealthBar"`).
*   `modName` (string): A unique identifier for your mod (e.g., `"MyAwesomeMod"`). This tells the library which mod "owns" this version of the HUD item. The string `"vanilla"` is reserved for SRB2's default HUD.
*   `itemFunc` (function, *optional*): The Lua function that will actually draw your HUD item on the screen. The arguments this function receives depend on the `hook` it's attached to (see "HUD Hooks" below).
*   `hook` (string, *optional*): Specifies *when* your `itemFunc` should run. For new custom HUD items, this defaults to `"game"`. See "HUD Hooks" for available options.
*   `drawlayer` (number, *optional*): Determines the rendering order. Higher numbers draw on top of lower numbers. Defaults to `0` for custom items.
*   `modPriority` (number, *optional*): A value from `1` (low) to `3` (high) that helps the library decide which mod's version of a HUD item to use if multiple mods modify the same item. Defaults to `1`.
    *   **Mod Priority Explained:**
        The `modPriority` system helps resolve conflicts when multiple mods try to modify the same HUD element, avoiding issues related to mod load order. When `customhud.SetupItem` is called for an existing item, it will check the `modPriority`. If the new `modName` has a *higher or equal* priority than the currently active `modName`, the HUD item will switch to the new one.

        **Example:** If "Styles HUD" (priority 3) and "Gamma Character Mod" (priority 1) both try to modify the "time" HUD element, "Styles HUD" will take precedence and its version of "time" will be displayed, even if "Gamma" is loaded later. This ensures that higher-priority overhauls (like "Styles") aren't disrupted by simple replacements (like "Gamma's time display").

        Here's a breakdown of the priority levels:
        *   `0` = vanilla only (reserved for the base game)
        *   `1` = Additional HUD elements in vanilla style / Legacy items
        *   `2` = Simple replacements (e.g., changing "Rings" to "Coins")
        *   `3` = Overhauling HUD mods / Total conversions

**Usage Examples:**

**1. Creating a new custom HUD item:**

```lua
-- Define a function to draw your custom HUD item
local function drawMyCustomItem(v, player, camera)
    -- Your drawing code here
    v.drawScaled(10, 10, FRACUNIT, v.cachePatch("MYLOGO"), V_SNAPTOTOPLEFT)
    v.drawText(20, 20, "Hello, Custom HUD!", V_WHITE)
end

-- Register your custom HUD item
customhud.SetupItem("myCustomHUDItem", "MyAwesomeMod", drawMyCustomItem, "game", 200)
```

**2. Overwriting a default HUD item:**

```lua
-- Define a function to draw a custom Rings counter
local function drawCustomRings(v, player, camera)
    v.drawText(10, 50, "You have " .. player.rings .. " shiny rings!", V_GREEN)
end

-- Replace the default "rings" HUD item with your custom version
customhud.SetupItem("rings", "MyAwesomeMod", drawCustomRings, "game", 100, 2)
```

**3. Switching to a different mod's version (if already defined):**

If your mod defines multiple versions of a HUD item (e.g., for different player states), or if you want to switch to another mod's version, you can call `SetupItem` with just the `itemName` and `modName` to activate it, provided the priority allows it.

```lua
-- Assuming "AnotherMod" has already defined a version of "rings" with suitable priority
customhud.SetupItem("rings", "AnotherMod")
```

### `customhud.AddItem(itemName, modName, itemFunc, [hook, drawlayer, modPriority])`

This function is similar to `customhud.SetupItem` but **only creates or updates a mod's definition of a HUD item**. It will **not automatically switch** the currently active HUD item to your mod's version, even if your mod has a higher priority. This is useful if you want to define a HUD item for later use without immediately activating it.

### `customhud.SwapItem(itemName, modName)`

This function forces a specific HUD item to switch to a particular `modName`'s version, **regardless of mod priority**. This is particularly useful for character mods that need to ensure their specific HUD elements are active when that character is in play, bypassing the priority system for a direct switch. While the library's `hud.enable`/`hud.disable` functions (which replace vanilla ones) handle custom items, using `SwapItem` can be more explicit for character HUDs to guarantee their specific version is shown. Use this carefully, typically for internal logic or specific user commands, as it overrides the standard priority system.

---

## 2. Managing HUD Item Visibility

The Custom HUD Library overrides SRB2's default `hud.enable`, `hud.disable`, and `hud.enabled` functions, so you can use them directly to manage both default and custom HUD items.

### `hud.enable(itemName)`

Enables the specified HUD item, making it visible.

*   `itemName` (string): The name of the HUD item to enable.

```lua
hud.enable("myCustomHUDItem")
hud.enable("score") -- Enables the score counter
```

### `hud.disable(itemName)`

Disables the specified HUD item, hiding it.

*   `itemName` (string): The name of the HUD item to disable.

```lua
hud.disable("myCustomHUDItem")
hud.disable("rings") -- Disables the rings counter
```

### `hud.enabled(itemName)`

Checks if a HUD item is currently enabled.

*   `itemName` (string): The name of the HUD item to check.
*   Returns `true` if enabled, `false` otherwise.

```lua
if hud.enabled("time") then
    print("Time counter is visible!")
end
```

### `customhud.ItemExists(itemName)`

Checks if a HUD item with the given `itemName` has been defined at all by any mod (or is a default item).

*   `itemName` (string): The name of the HUD item to check.
*   Returns `true` if the item exists, `false` otherwise.

---

## 3. Retrieving HUD Item Information

### `customhud.CheckType(itemName)`

Returns the `modName` of the mod that is currently active for a given HUD item.

*   `itemName` (string): The name of the HUD item.
*   Returns the `modName` string (e.g., `"vanilla"`, `"MyAwesomeMod"`) or `nil` if the item doesn't exist.

```lua
print("Rings HUD is currently using: " .. customhud.CheckType("rings"))
```

### `customhud.GetVersionNum()`

Returns the current version number of the Custom HUD Library.

---

## 4. Advanced HUD Control

### `customhud.ChainType(itemName, target)`

This function allows you to link the enabled/disabled status of one HUD item to another. If the `target` item is enabled/disabled, the `itemName` item will also be enabled/disabled. This is useful for grouping related HUD elements.

*   `itemName` (string): The name of your custom HUD item that will follow the target.
*   `target` (string): The name of the HUD item it should follow.

**Note:** Only custom HUD items can be chained. Vanilla items cannot be chained *from*. Chaining also prevents logical loops.

```lua
-- If 'score' is enabled/disabled, 'myCustomScoreDisplay' will also be.
customhud.ChainType("myCustomScoreDisplay", "score")
```

### `customhud.metadata(itemName)`

This function creates or returns a table where you can store any custom data associated with a specific HUD item. This is useful for persistent state or configuration for your HUD elements.

*   `itemName` (string): The name of the HUD item.
*   Returns a table (`table?`).

```lua
local myHudData = customhud.metadata("myCustomHUDItem")
myHudData.currentAlpha = 200
myHudData.text = "Custom Text"
```

### `customhud.GetMeta()`

Returns a table containing global metadata variables for the HUD system, such as margins or whether the HUD should ease in/out.

*   Returns a table.

---

## 5. SRB2's `hud.add` Replacement and `addHook`

The Custom HUD Library replaces SRB2's native `hud.add` and `addHook` functions to better integrate with its system.

### `hud.add(func, hook, ...)` (Replaced)

When you call `hud.add` now, instead of directly adding a raw drawing function, the library intercepts it. It stores your function (`func`) as a "raw addition" under the specified `hook`. This allows the library to potentially manage or toggle these raw additions later.

### `addHook("HUD", func, specifics, ...)` (Replaced)

Similar to `hud.add`, if you use `addHook` with the type `"HUD"`, it will also be handled by the library's raw addition system. For other hook types, `addHook` behaves as usual.

This means that if you use `hud.add` or `addHook("HUD", ...)` in your mod, those functions are now trackable by the Custom HUD Library and can be toggled via its raw addition management functions.

---

## 6. Managing "Raw" HUD Additions (Advanced)

Some mods might add HUD elements using the traditional `hud.add` or `addHook("HUD", ...)` without explicitly using `customhud.SetupItem`. The Custom HUD Library still tracks these as "raw additions," providing tools to inspect and toggle them.

### `customhud.CheckRaws(hook, path, [archive, funcname, line])`

This function helps identify if a "raw" HUD addition exists based on its debug information (where it was defined in the code).

*   `hook` (string): The HUD hook type (e.g., `"game"`, `"scores"`).
*   `path` (string): The script path where the raw function was defined.
*   `archive` (string, *optional*): The archive (mod file) name.
*   `funcname` (string, *optional*): The name of the function.
*   `line` (string, *optional*): The line number where the function was defined.
*   Returns `true` if a matching raw addition is found and active, `false` otherwise.

### `customhud.ToggleRaws(hook, path, [archive, funcname, line], toggle)`

This function allows you to enable or disable specific "raw" HUD additions identified by their debug information.

*   `hook` (string): The HUD hook type.
*   `path` (string): The script path.
*   `archive` (string, *optional*): The archive (mod file) name.
*   `funcname` (string, *optional*): The name of the function.
*   `line` (string, *optional*): The line number.
*   `toggle` (boolean): `true` to enable, `false` to disable.

**Note:** The `customhud.rawAdditions` table (a nested table of raw additions per hook type) is directly exposed. Advanced modders can interact with this table directly to gain granular control over raw HUD elements, even potentially "graduating" them to full `customhud.SetupItem` management.

**MORE IMPORTANT NOTE:** The library has to be loaded first before any other HUD to be used in this context. It cannot retroactively register items.

---

## 7. HUD Hooks

HUD hooks define *when* and with what arguments your drawing function (`itemFunc`) will be called. It's important to match your function's signature to the hook's arguments.

Here are the primary hooks and their typical function signatures:

*   **`"game"`**: For drawing most in-game HUD elements.
    *   `function(v, player, camera)`
*   **`"scores"`**: For drawing elements on the scoreboard.
    *   `function(v)`
*   **`"gameandscores"`**: A special hook that runs during both "game" and "scores" hooks. The function signature is the same as `"scores"`.
    *   `function(v)`
*   **`"title"`**: For drawing elements on the main title screen.
    *   `function(v)`
*   **`"titlecard"`**: For drawing elements during level title cards.
    *   `function(v, player, ticker, endtime)`
*   **`"intermission"`**: For drawing elements during intermissions.
    *   `function(v)`
*   **`"gamemenu"`**: For drawing elements in certain game menus.
    *   `function(v, player)`
*   **`"overlay"`**: For drawing elements that should appear over almost everything else in-game.
    *   `function(v, player, camera)`
*   **`"system"`**: For general system-level drawing, usually for global effects.
    *   `function(v, player)`
*   **`"escpanel"`**: For drawing elements on the ESC menu.
    *   `function(v, x, y, width, height)`
*   **`"continue"`**: For drawing elements on the continue screen.
    *   `function(v, player, x, y, scale, skin, sprite2, frame, rotation, color, ticker, continuing)`
*   **`"playersetup"`**: For drawing elements on the player setup screen.
    *   `function(v, player, x, y, scale, skin, sprite2, frame, rotation, color, ticker, paused)`

---

## 8. Default SRB2 HUD Items

The library automatically registers and manages SRB2's default HUD elements. Here's a list of some of these default items and their associated hooks:

*   `"stagetitle"`: `"titlecard"`
*   `"textspectator"`: `"game"`
*   `"crosshair"`: `"game"`
*   `"powerups"`: `"game"`
*   `"score"`: `"game"`
*   `"time"`: `"game"`
*   `"rings"`: `"game"`
*   `"lives"`: `"game"`
*   `"input"`: `"game"`
*   `"gameover"`: `"game"`
*   `"pause"`: `"game"`
*   `"cecho"`: `"game"`
*   `"chat"`: `"game"`
*   `"itemhunt"`: `"game"`
*   `"weaponrings"`: `"game"`
*   `"powerstones"`: `"game"`
*   `"teamscores"`: `"gameandscores"`
*   `"nightslink"`, `"nightsdrill"`, `"nightsrings"`, `"nightsscore"`, `"nightstime"`, `"nightsrecords"`: `"game"`
*   `"rankings"`, `"coopemeralds"`, `"tokens"`, `"tabemblems"`: `"scores"`
*   `"intermissiontally"`, `"intermissiontitletext"`, `"intermissionmessages"`, `"intermissionemeralds"`: `"intermission"`

You can overwrite any of these items using `customhud.SetupItem` with your `modName`.

---

## 9. Console Commands

The library also adds several console commands for testing and debugging HUD items. These are `COM_LOCAL` commands, meaning they can only be used by the local player in single-player or as a client.

*   `customhud_force_enableitem <itemName>`: Forces a specific HUD item to be enabled.
*   `customhud_force_disableitem <itemName>`: Forces a specific HUD item to be disabled.
*   `customhud_force_reset`: Enables all default SRB2 HUD items.
*   `customhud_setmod <modName>`: Attempts to switch all currently active HUD items (that have a version defined by `<modName>`) to use that `modName`'s version.
*   `customhud_setitem <itemName> <modName>`: Attempts to switch a specific `itemName` to use the version defined by `modName`.
*   `customhud_getitemtype <itemName>`: Prints the `modName` of the currently active version for `itemName`.
*   `customhud_rawlist <hook>`: Prints debug information about all "raw additions" (functions added directly via `hud.add` or `addHook("HUD", ...)`) for a given hook type.

---

## 10. Font System

The library includes a robust custom font system, allowing modders to define and draw text using their own custom fonts from patches. While powerful, it's a more advanced topic and less central to the primary goal of HUD item management.

Key functions include:
*   `customhud.SetupFont(fontName, [kerning, space, mono])`: Defines a new variable-width or mono-spaced font.
*   `customhud.SetupNumberFont(fontName, [kerning, space, mono])`: Defines a number-only font (legacy support).
*   `customhud.GetFont(fontName)`: Retrieves font data.
*   `customhud.CustomFontStringWidth(v, str, fontName, [scale])`: Calculates the width of a string with a custom font.
*   `customhud.CustomFontChar(v, x, y, charByte, fontName, [flags, scale, color])`: Draws a single character.
*   `customhud.CustomFontString(v, x, y, str, fontName, [flags, align, scale, color])`: Draws an entire string.
*   `customhud.CustomNumWidth(v, num, fontName, [padding, scale])`: Calculates width for numbers.
*   `customhud.CustomNum(v, x, y, num, fontName, [padding, flags, align, scale, color])`: Draws a number.

These functions handle patch caching, character spacing, scaling, and alignment for custom text rendering.