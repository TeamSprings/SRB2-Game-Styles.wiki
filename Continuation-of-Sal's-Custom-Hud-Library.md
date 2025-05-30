# Originally TehRealSal's library, continued under Team Springs wing.

## Documentation written by Gemini AI LLM 


The `customhud` library is a powerful tool for SRB2 modders that makes managing and creating HUD (Heads-Up Display) elements much easier and more organized. Instead of directly interacting with the game's built-in `hud.add`, `hud.enable`, and `hud.disable` functions, `customhud` provides a structured way to define your HUD items, allowing them to coexist peacefully with other mods and the base game.

### Why use `customhud`?

*   **Avoid Conflicts:** Multiple mods trying to draw to the same HUD element (like the Rings counter) can cause issues. `customhud` helps manage these conflicts by allowing different "versions" or "types" of a HUD item (e.g., a "vanilla" rings counter, a "coin" rings counter from a mod).
*   **Easy Management:** You can easily enable, disable, or switch between different visual styles for HUD items.
*   **Custom HUD Elements:** Create entirely new HUD elements that the base game doesn't have.
*   **Font Management:** A dedicated system for creating and drawing with custom bitmap fonts.

### Core Concepts

Before diving into the functions, let's understand some key terms used in `customhud`:

*   **HUD Item:** In `customhud`, a "HUD Item" is a specific piece of information displayed on the screen, like "rings," "time," "score," or even a custom health bar you create. Each HUD item can have multiple "types" (different visual styles or functions) associated with it.
*   **`modName` (Mod Identifier):** A unique string that identifies *your* mod or a specific visual style for a HUD item. For example, if you make a mod that changes rings to coins, your `modName` might be `"MyCoinMod"`. The string `"vanilla"` is reserved for the game's default HUD elements and cannot be used for your custom items.
*   **`hookType`:** This determines *when* and *where* your HUD item will be drawn. Common `hookTypes` include:
    *   `"game"`: Drawn during normal gameplay.
    *   `"scores"`: Drawn when the scoreboard is up.
    *   `"gameandscores"`: Drawn during both gameplay and when the scoreboard is up.
    *   `"menu"`: Drawn in menus.
    *   `"titlecard"`: Drawn during title cards (e.g., "ACT 1").
    *   ...and others listed in the `customhud.hookTypes` table within the script.
*   **`drawlayer`:** A number that controls the drawing order of HUD items. Higher numbers are drawn *on top* of lower numbers. This is useful for ensuring your HUD elements don't get covered by others.
*   **`modPriority`:** A number (1, 2, or 3) that helps `customhud` decide which `modName` to display if multiple mods try to modify the same HUD item. Higher `modPriority` values (e.g., 3 for "total conversion" mods) will generally override lower ones.
    *   `0`: Vanilla (don't use for your mods).
    *   `1`: Additional HUD elements in vanilla style / Legacy items.
    *   `2`: Simple replacements (e.g., Rings -> Coins).
    *   `3`: Overhauling HUD mods/total conversions.

---

### Detailed Function Documentation

Here's a breakdown of the most important functions you'll use as a modder:

#### 1. Core HUD Item Management

*   `customhud.GetVersionNum()`
    *   **Purpose:** Returns the version number of the `customhud` library you're using.
    *   **Parameters:** None.
    *   **Returns:** A table of numbers, e.g., `{4, 1}` for version 4.1.
    *   **Use Case:** Mostly for debugging or ensuring compatibility with specific `customhud` features.
        ```lua
        local version = customhud.GetVersionNum()
        print("CustomHUD version: " .. table.concat(version, "."))
        ```

*   `customhud.FindItem(itemName)`
    *   **Purpose:** Searches for an existing HUD item by its name and returns its internal data.
    *   **Parameters:**
        *   `itemName` (string): The name of the HUD item (e.g., `"rings"`, `"time"`, or your custom item's name).
    *   **Returns:** A table containing details like `name`, `funcs` (available drawing functions), `type` (current active type), `enabled`, `layer`, `isDefaultItem`, and `metadata` if found; otherwise, `nil`.
    *   **Use Case:** Useful if you need to inspect the properties of a HUD item for debugging or advanced logic.
        ```lua
        local ringsItem = customhud.FindItem("rings")
        if ringsItem then
            print("Rings item current type: " .. ringsItem.type)
        else
            print("Rings item not found!")
        end
        ```

*   `customhud.ItemExists(itemName)`
    *   **Purpose:** Checks if a HUD item with the given name has already been defined by `customhud`.
    *   **Parameters:**
        *   `itemName` (string): The name of the HUD item.
    *   **Returns:** `true` if the item exists, `false` otherwise.
    *   **Use Case:** Before trying to modify an item, you might want to check if it exists, though `SetupItem` usually handles this gracefully.
        ```lua
        if customhud.ItemExists("myCustomHealthBar") then
            print("My custom health bar is already defined.")
        end
        ```

*   `customhud.enable(itemName)`
    *   **Purpose:** Enables a specific HUD item, making it visible. This function should be used instead of the base game's `hud.enable`.
    *   **Parameters:**
        *   `itemName` (string): The name of the HUD item to enable.
    *   **Returns:** `true` if the item was found and enabled, `false` otherwise.
    *   **Use Case:** Turn on a HUD element.
        ```lua
        customhud.enable("rings") -- Make the rings counter visible
        customhud.enable("myCustomScoreDisplay") -- Make your custom score display visible
        ```
    *   **Important Note:** If `ChainType` has been used, enabling `itemName` will also enable any chained items.

*   `customhud.disable(itemName)`
    *   **Purpose:** Disables a specific HUD item, hiding it from view. This function should be used instead of the base game's `hud.disable`.
    *   **Parameters:**
        *   `itemName` (string): The name of the HUD item to disable.
    *   **Returns:** `true` if the item was found and disabled, `false` otherwise.
    *   **Use Case:** Turn off a HUD element.
        ```lua
        customhud.disable("time") -- Hide the time counter
        ```
    *   **Important Note:** If `ChainType` has been used, disabling `itemName` will also disable any chained items.

*   `customhud.enabled(itemName)`
    *   **Purpose:** Checks if a specific HUD item is currently enabled (visible). This function should be used instead of the base game's `hud.enabled`.
    *   **Parameters:**
        *   `itemName` (string): The name of the HUD item to check.
    *   **Returns:** `true` if the item is enabled, `false` otherwise.
    *   **Use Case:** Check the visibility status of a HUD element.
        ```lua
        if customhud.enabled("rings") then
            print("Rings are currently visible.")
        end
        ```

*   `customhud.CheckType(itemName)`
    *   **Purpose:** Returns the `modName` (type) that a HUD item is currently using.
    *   **Parameters:**
        *   `itemName` (string): The name of the HUD item.
    *   **Returns:** The `modName` string (e.g., `"vanilla"`, `"MyCoinMod"`) if the item exists, otherwise `nil`.
    *   **Use Case:** Determine which mod's version of a HUD item is currently active.
        ```lua
        local currentRingsType = customhud.CheckType("rings")
        print("Current rings display: " .. (currentRingsType or "N/A"))
        ```

*   `customhud.ChainType(itemName, target)`
    *   **Purpose:** Links the enabled/disabled status of `itemName` to `target`. When `target` is enabled or disabled, `itemName` will also be enabled or disabled accordingly. This is useful for creating groups of HUD elements that always appear or disappear together.
    *   **Parameters:**
        *   `itemName` (string): The name of the HUD item that *will be affected*. This must be a *custom* HUD item (not a default game item like "rings").
        *   `target` (string): The name of the HUD item that *controls* `itemName`'s status. This can be a default item or another custom item.
    *   **Returns:** Nothing.
    *   **Use Case:** Imagine you have a custom "health bar" (`myHealthBar`) and a custom "energy bar" (`myEnergyBar`). You want them both to appear whenever the "rings" counter (`rings`) is visible.
        ```lua
        -- First, ensure your custom HUD items are defined (e.g., using customhud.SetupItem)
        -- customhud.SetupItem("myHealthBar", "MyMod", myHealthBarFunc, "game", 200)
        -- customhud.SetupItem("myEnergyBar", "MyMod", myEnergyBarFunc, "game", 200)

        -- Now, chain them to "rings"
        customhud.ChainType("myHealthBar", "rings")
        customhud.ChainType("myEnergyBar", "rings")

        -- Now, if 'rings' is disabled, 'myHealthBar' and 'myEnergyBar' will also be disabled.
        -- If 'rings' is enabled, they will also be enabled.
        ```
    *   **Important Notes:**
        *   `itemName` *must* be a custom item. Vanilla items cannot be chained.
        *   Chaining is one-way: `target` controls `itemName`, but `itemName` does not control `target`.
        *   No "chain reactions" or infinite loops are created.

*   `customhud.SetupItem(itemName, modName, itemFunc, hook, drawlayer, modPriority)`
    *   **Purpose:** This is the *main function* you'll use to define, modify, or switch HUD items. It's incredibly versatile.
        *   **Create New Item:** If `itemName` doesn't exist, it creates a new custom HUD item.
        *   **Modify Existing Item:** If `itemName` exists, it adds or updates a specific `modName`'s drawing function (`itemFunc`) and layer for that item.
        *   **Switch Item Type:** If `modPriority` allows, it can switch the active `modName` for an existing item.
    *   **Parameters:**
        *   `itemName` (string): The name of the HUD item. Can be a default item (e.g., `"rings"`) or a new string for a custom item (e.g., `"myHealthBar"`).
        *   `modName` (string): Your unique identifier for this version/style of the HUD item (e.g., `"MyAwesomeHUD"`). Cannot be `"vanilla"` for custom items.
        *   `itemFunc` (function, optional): The Lua function that will draw this HUD item. The parameters this function receives depend on the `hook` type (see `hookType` section above). If you're just switching an existing item, you can omit this.
        *   `hook` (string, optional): **Required for new custom items.** Specifies when the `itemFunc` will be called. Defaults to `"game"` if omitted for new items. Examples: `"game"`, `"scores"`, `"titlecard"`, `"gameandscores"`.
        *   `drawlayer` (number, optional): Controls drawing order. Higher numbers draw on top. Defaults to `0` (plus an internal offset) if omitted for new items.
        *   `modPriority` (number, optional): Sets the priority for your `modName` (1-3). Defaults to `1`.
    *   **Returns:** `true` if successful, `false` if an error occurred (e.g., invalid parameters).
    *   **`itemFunc` Parameters (depending on `hook`):**
        *   `hook = "game"`: `function(v, player, camera)`
        *   `hook = "scores"`: `function(v)`
        *   `hook = "titlecard"`: `function(v, player, ticker, endtime)`
        *   `hook = "gameandscores"`: `function(v)`
        *   `v` is always the `videolib` object, used for drawing.
    *   **Use Cases:**
        *   **Define a new custom HUD item:**
            ```lua
            -- Define a function to draw your custom health bar
            local function myHealthBarDrawer(v, player, camera)
                -- Example: Draw a simple red rectangle for health
                local health = player.health
                local maxHealth = player.maxhealth
                local barWidth = 100 * FRACUNIT -- Use FRACUNIT for scaled drawing
                local currentWidth = (health / maxHealth) * barWidth

                v.drawFill(FRACUNIT*10, FRACUNIT*10, currentWidth, FRACUNIT*10, V_RED) -- Red fill
                v.drawRect(FRACUNIT*10, FRACUNIT*10, barWidth, FRACUNIT*10, V_WHITE) -- White border
                v.drawString(FRACUNIT*12, FRACUNIT*12, "HEALTH: " .. health, V_WHITE) -- Health text
            end

            -- Register your custom health bar with customhud
            customhud.SetupItem(
                "myHealthBar",      -- itemName: Unique name for your HUD item
                "MyMod",            -- modName: Your mod's identifier
                myHealthBarDrawer,  -- itemFunc: The function that draws it
                "game",             -- hook: Draw during gameplay
                200,                -- drawlayer: Draw on top of most other things
                2                   -- modPriority: Medium priority
            )
            ```
        *   **Replace the default "rings" display with "coins":**
            ```lua
            -- Define a function to draw your custom "coins" display
            local function myCoinsDrawer(v, player, camera)
                local rings = player.rings
                v.drawString(FRACUNIT*20, FRACUNIT*20, "COINS: " .. rings, V_YELLOW)
            end

            -- Set up the "rings" item to use your "MyModCoins" type
            customhud.SetupItem(
                "rings",            -- itemName: The existing HUD item "rings"
                "MyModCoins",       -- modName: Your mod's identifier for this style
                myCoinsDrawer,      -- itemFunc: Your custom drawing function
                nil,                -- hook: No need to specify for existing items
                nil,                -- drawlayer: No need to specify for existing items
                2                   -- modPriority: Simple replacement
            )
            ```
        *   **Switch back to vanilla "rings" (if another mod changed it):**
            ```lua
            customhud.SetupItem("rings", "vanilla")
            ```
        *   **Switch to your "coins" display (if already defined):**
            ```lua
            customhud.SetupItem("rings", "MyModCoins")
            ```
    *   **Important Notes:**
        *   When creating a *new* HUD item, `itemFunc` and `hook` are essential.
        *   `drawlayer` and `modPriority` are important for managing how your HUD item interacts with others.
        *   The `v` parameter in `itemFunc` is crucial for all drawing operations (e.g., `v.drawString`, `v.drawPatch`, `v.drawFill`).

*   `customhud.AddItem(itemName, modName, itemFunc, hook, drawlayer, modPriority)`
    *   **Purpose:** Similar to `SetupItem`, but it *only creates or adds a new type* for an item. It *will not switch* the currently active `modName` for an item, regardless of `modPriority`. This is useful if you want to *provide an alternative* without forcing it on the player.
    *   **Parameters:** Same as `SetupItem`.
    *   **Returns:** `true` if successful, `false` if an error occurred.
    *   **Use Case:** If you want to offer a "coin" display for rings, but you don't want your mod to automatically switch to it if another mod with higher priority is already active. The player would then have to use console commands (`customhud_setitem`) to switch to your version.
        ```lua
        -- Define your custom "coins" display function (same as before)
        local function myCoinsDrawer(v, player, camera)
            local rings = player.rings
            v.drawString(FRACUNIT*20, FRACUNIT*20, "COINS: " .. rings, V_YELLOW)
        end

        -- Add your "MyModCoins" type to the "rings" item, but don't force a switch
        customhud.AddItem(
            "rings",
            "MyModCoins",
            myCoinsDrawer,
            nil,
            nil,
            2
        )
        -- The "rings" item will only switch to "MyModCoins" if no other mod has set it,
        -- or if the player manually switches using customhud_setitem.
        ```

*   `customhud.SwapItem(itemName, modName)`
    *   **Purpose:** Forces a HUD item to switch to a specific `modName` if that `modName`'s function is already defined for the item. This bypasses `modPriority` checks.
    *   **Parameters:**
        *   `itemName` (string): The name of the HUD item.
        *   `modName` (string): The `modName` to switch to.
    *   **Returns:** `true` if the item was found and the `modName` exists for it, `false` otherwise.
    *   **Use Case:** Primarily used internally by `customhud`'s console commands. Modders should generally use `SetupItem` for switching, unless they specifically need to override priority.
        ```lua
        -- Force the "rings" item to use "MyModCoins" (assuming it was added with AddItem or SetupItem previously)
        customhud.SwapItem("rings", "MyModCoins")
        ```
    *   **Important Note:** Use this with caution, as it can override other mods' intended behavior.

#### 2. Console Commands

`customhud` provides several console commands for players to manage HUD items directly in-game. These are useful for debugging or for players to customize their HUD.

*   `customhud_force_enableitem <itemName>`
    *   **Purpose:** Forces a specific HUD item to be enabled (visible), even if it was previously disabled.
    *   **Example:** `customhud_force_enableitem rings`

*   `customhud_force_disableitem <itemName>`
    *   **Purpose:** Forces a specific HUD item to be disabled (hidden).
    *   **Example:** `customhud_force_disableitem time`

*   `customhud_force_reset`
    *   **Purpose:** Re-enables all default (vanilla) HUD items. Useful if your HUD gets messed up by conflicting mods.
    *   **Example:** `customhud_force_reset`

*   `customhud_setmod <modName>`
    *   **Purpose:** Attempts to switch *all* HUD items that have a version defined by `<modName>` to use that version. This is a global switch.
    *   **Example:** If you have a mod named `"MyAwesomeHUD"` that defines styles for "rings", "time", and "score", this command will try to switch all of them to your mod's style.
        `customhud_setmod MyAwesomeHUD`
        `customhud_setmod vanilla` (to switch everything back to vanilla if possible)

*   `customhud_setitem <itemName> <modName>`
    *   **Purpose:** Switches a *single* specified HUD item (`itemName`) to use the version defined by `modName`.
    *   **Example:** `customhud_setitem rings MyModCoins` (to switch only the rings display to your "coins" version)

*   `customhud_getitemtype <itemName>`
    *   **Purpose:** Prints the currently active `modName` for a given HUD item to the console.
    *   **Example:** `customhud_getitemtype rings` (might print `vanilla` or `MyModCoins`)

#### 3. Metadata

*   `customhud.metadata(itemName)`
    *   **Purpose:** Provides a way to store and retrieve custom data associated with a specific HUD item. This is a powerful feature for modders to add extra properties or state to their HUD elements.
    *   **Parameters:**
        *   `itemName` (string): The name of the HUD item.
    *   **Returns:** A table (which will be created if it doesn't exist) where you can store any data you want for that item. Returns `nil` if `itemName` is invalid or not found.
    *   **Use Case:** You might want to store a custom timer, a specific animation state, or configuration options for your HUD item.
        ```lua
        -- Get the metadata table for your custom health bar
        local healthBarMeta = customhud.metadata("myHealthBar")

        -- Store some data in it
        if healthBarMeta then
            healthBarMeta.lastHealthValue = player.health
            healthBarMeta.animationFrame = 5
            healthBarMeta.isFlashing = true
        end

        -- Later, in your drawing function (myHealthBarDrawer), you can access this data:
        -- local healthBarMeta = customhud.metadata("myHealthBar")
        -- if healthBarMeta and healthBarMeta.isFlashing then
        --     -- Draw flashing effect
        -- end
        ```

*   `customhud.GetMeta()`
    *   **Purpose:** Returns a global metadata table for `customhud` itself, primarily for system-wide settings like `easeInOut`, `hide`, and margin values.
    *   **Parameters:** None.
    *   **Returns:** A table containing global HUD settings.
    *   **Use Case:** Check or modify global HUD behavior.
        ```lua
        local globalHudSettings = customhud.GetMeta()
        if globalHudSettings.hide then
            print("HUD is globally hidden.")
        end
        -- You could potentially set these values, though typically they are controlled by other game systems or mod options.
        -- globalHudSettings.margin_left = 50
        ```

#### 4. Custom Font System

`customhud` provides a robust system for defining and drawing with custom bitmap fonts, useful for unique text displays.

*   `customhud.SetupFont(fontName, kerning, space, mono)`
    *   **Purpose:** Defines a new custom bitmap font. You must call this *before* trying to draw with the font.
    *   **Parameters:**
        *   `fontName` (string): The prefix for your font's patches (e.g., `"MYFONT"`). This name is combined with character ASCII codes (e.g., `MYFONT065` for 'A'). Max 5 characters.
        *   `kerning` (number, optional): Horizontal spacing between characters. Negative values make characters overlap. Defaults to `0`.
        *   `space` (number, optional): Width of a space character. Defaults to `4`.
        *   `mono` (number, optional): If provided, all characters will have this fixed width (monospaced). Otherwise, characters use their patch's natural width.
    *   **Returns:** The font table if successful, `nil` if there's an error (e.g., invalid `fontName`).
    *   **Use Case:** Define a font for your mod.
        ```lua
        -- Assuming you have patches like "MYFONT065.png", "MYFONT066.png", etc. in your mod's PK3
        customhud.SetupFont("MYFONT", -1, 6) -- My font, slight overlap, wider spaces
        ```
    *   **Important Notes:**
        *   The font patches must be named according to `fontName` followed by the 3-digit ASCII code (e.g., `MYFONT065` for 'A').
        *   Font patches must be loaded into the game (e.g., in a PK3/ZIP file).

*   `customhud.GetFont(fontName)`
    *   **Purpose:** Retrieves the data table for a previously defined font.
    *   **Parameters:**
        *   `fontName` (string): The name of the font.
    *   **Returns:** The font's data table if found, otherwise `nil`.
    *   **Use Case:** Get font data for advanced operations, though usually you just pass the `fontName` string to drawing functions.

*   `customhud.CustomFontStringWidth(v, str, fontName, scale)`
    *   **Purpose:** Calculates the pixel width of a string if drawn with a specific custom font.
    *   **Parameters:**
        *   `v` (videolib): The `videolib` object.
        *   `str` (string): The text string.
        *   `fontName` (string): The name of the custom font (must be defined with `SetupFont`).
        *   `scale` (number, optional): Scaling factor for the font (e.g., `FRACUNIT` for normal size, `FRACUNIT/2` for half size).
    *   **Returns:** The width in pixels.
    *   **Use Case:** Useful for aligning text (e.g., centering).
        ```lua
        local text = "Hello World!"
        local font = "MYFONT"
        local textWidth = customhud.CustomFontStringWidth(v, text, font, FRACUNIT)
        local centerX = (V_WIDTH - textWidth) / 2
        customhud.CustomFontString(v, centerX, 100, text, font, 0, "left", FRACUNIT, V_WHITE)
        ```

*   `customhud.CustomFontString(v, x, y, str, fontName, flags, align, scale, color)`
    *   **Purpose:** Draws an entire string using a custom font. This is the most common function for drawing text.
    *   **Parameters:**
        *   `v` (videolib): The `videolib` object.
        *   `x`, `y` (number): Coordinates for the text.
        *   `str` (string): The text string to draw.
        *   `fontName` (string): The name of the custom font.
        *   `flags` (number, optional): Drawing flags (e.g., `V_SNAPTOTOP`).
        *   `align` (string, optional): Text alignment: `"left"` (default), `"center"`, or `"right"`.
        *   `scale` (number, optional): Scaling factor.
        *   `color` (number, optional): Color (use `V_RED`, `V_BLUE`, `V_WHITE`, etc., or `skincolors` constants).
    *   **Returns:** Nothing.
    *   **Use Case:** Draw text on the screen using your custom font.
        ```lua
        -- Draw "SCORE" centered at the top of the screen
        customhud.CustomFontString(
            v,
            V_WIDTH/2,  -- X coordinate (center of screen)
            10,         -- Y coordinate
            "SCORE",    -- The text
            "MYFONT",   -- Your custom font name
            0,          -- No special flags
            "center",   -- Align text to center
            FRACUNIT,   -- Normal scale
            V_WHITE     -- White color
        )
        ```

*   `customhud.SetupNumberFont(fontName, kerning, space, mono)`
    *   **Purpose:** Defines a special font specifically for drawing numbers (0-9). The patch naming convention is `fontName` followed by the digit (e.g., `MYNUMFONT0`, `MYNUMFONT1`). `fontName` can be up to 7 characters.
    *   **Parameters:** Same as `SetupFont`.
    *   **Returns:** The font table if successful, `nil` if error.
    *   **Use Case:** If you have a font specifically designed for numbers and want to use the `CustomNum` function.
        ```lua
        -- Assuming patches like "BIGNUM0.png", "BIGNUM1.png", etc.
        customhud.SetupNumberFont("BIGNUM", 0, 8, 16) -- Big numbers, fixed width 16
        ```

*   `customhud.CustomNumWidth(v, num, fontName, padding, scale)`
    *   **Purpose:** Calculates the width of a number drawn with a custom number font.
    *   **Parameters:**
        *   `v` (videolib)
        *   `num` (number): The number to measure.
        *   `fontName` (string): The name of the number font.
        *   `padding` (number, optional): Number of leading zeroes for padding (e.g., `3` for `007`).
        *   `scale` (number, optional): Scaling factor.
    *   **Returns:** The width in pixels.
    *   **Use Case:** Aligning numbers.

*   `customhud.CustomNum(v, x, y, num, fontName, padding, flags, align, scale, color)`
    *   **Purpose:** Draws a number using a custom number font.
    *   **Parameters:**
        *   `v` (videolib)
        *   `x`, `y` (number): Coordinates.
        *   `num` (number): The number to draw.
        *   `fontName` (string): The name of the number font.
        *   `padding` (number, optional): Number of leading zeroes.
        *   `flags` (number, optional): Drawing flags.
        *   `align` (string, optional): Alignment (`"left"`, `"center"`, `"right"`).
        *   `scale` (number, optional): Scaling factor.
        *   `color` (number, optional): Color.
    *   **Returns:** Nothing.
    *   **Use Case:** Draw score, time, or other numerical values with a custom number font.
        ```lua
        local score = 12345
        customhud.CustomNum(
            v,
            V_WIDTH - 20, -- X (near right edge)
            20,           -- Y
            score,        -- The number
            "BIGNUM",     -- Your custom number font
            5,            -- Pad with leading zeroes to 5 digits (e.g., 00123)
            0,
            "right",      -- Align to the right
            FRACUNIT,
            V_GREEN
        )
        ```

### Tips for SRB2 Modders (Low Skill Lua)

1.  **Start Simple:** Don't try to rewrite the entire HUD at once. Start by changing one small element, like the rings counter, or adding a very simple new one.
2.  **Use `SetupItem`:** This is your primary function for creating and modifying HUD elements. It's the most versatile.
3.  **Understand `hook` and `itemFunc`:** The `hook` tells `customhud` *when* to draw, and `itemFunc` is *what* to draw. Make sure your `itemFunc` takes the correct parameters for its `hook` type (e.g., `function(v, player, camera)` for `"game"` hook).
4.  **`v` is your drawing tool:** The `v` parameter in your `itemFunc` is the `videolib` object. Use functions like `v.drawString`, `v.drawPatch`, `v.drawFill`, `v.drawRect` to put things on screen.
5.  **Coordinates and `FRACUNIT`:** SRB2's screen coordinates usually start at `(0,0)` in the top-left. `FRACUNIT` is a constant (usually `65536`) used for fixed-point math, often used with scaling. For simple pixel coordinates, you can often just use integers, but for scaled drawing (especially with `v.drawScaled` or `scale` parameters), multiplying by `FRACUNIT` is important.
6.  **Patches:** If you want to draw images, you need to create "patches" (PNG files) and load them into your mod's PK3/ZIP. Then use `v.drawPatch("PATCHNAME", x, y)`.
7.  **Debugging is your friend:**
    *   Use `print("Your message here")` in your Lua code to see messages in the SRB2 console.
    *   Use `customhud_getitemtype <itemName>` in the SRB2 console to check what type a HUD item is currently using.
    *   Check the SRB2 console for `WARNING` messages from `customhud`. They often tell you exactly what went wrong.
8.  **Mod Priority:** Use `modPriority` wisely. If your mod is just a small tweak, use `1` or `2`. If it's a complete HUD overhaul, `3` might be appropriate.
9.  **Experiment:** The best way to learn is to try things out. Make small changes, test them, and see what happens.
10. **Community:** Don't be afraid to ask for help in the SRB2 modding community forums or Discord!