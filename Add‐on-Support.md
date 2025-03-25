***

# Styles - Add-on Support since 3.255 internal beta

***


### Custom Life Icons

Each style pack's HUD style features the ability to take custom icons. Allowing custom content creator by mere insert of appropriately named graphic to Graphics folder to add custom icon.

There are currently 2 variants, following this naming scheme.

1. Normal forms ----> "STYLES_\<Pack\>LIFE_\<Character\>"
2. Super forms ------> "STYLES_**S**\<Pack\>LIFE_\<Character\>"

- Replace \<Pack\> with corresponding pack index
- Replace \<Character\> with corresponding name of the character

#### These are current indexes for each HUD style:

- Sonic 1/2            hud: S1
- Sonic 3              hud: S3
- Sonic CD             hud: CD
- Sonic Mania          hud: MA
- Sonic 3D Blast       hud: B3D

- Sonic Advance 1      hud: ADV1
- Sonic Advance 2      hud: ADV2
- Sonic Advance 3      hud: ADV3
- Sonic Rush           hud: RUSH
- Sonic Rush Adventure hud: RHAD
- Sonic Colors DS      hud: CODS

- Sonic Adventure 2    hud: ADV

#### Example: STYLES_S1LIFE_SONIC

***

### Custom Sonic Advance 3 Rings Icon

Similarly to life icons, you can add custom graphics for each character string.

Format: "STYLES_ADV3RINGS_\<Character\>"

#### Example: STYLES_ADV3RINGS_SONIC

***

### Adventure Style Level Header Options

#### Some options to customize an Adventure title card into a level header:
`1. Ability to force title card's color ----> Lua.styles_titlecard_color` <br />
`Ex: "Lua.styles_titlecard_color = SKINCOLOR_RED"` [Color Options](https://www.wiki.srb2.org/wiki/List_of_skin_colors)

`2. Ability to swap out "Stage: XX"----------> Lua.styles_dc_stagenum` <br />
`Ex: "Lua.styles_dc_stagenum = 4"`

`3. Ability to remove extended fade ---------> Lua.styles_titlecard_nofade` <br />
`Ex: "Lua.styles_titlecard_nofade = 1"`

`4. Adds Mission Header to Subtitle ---------> Lua.styles_mission` <br />
`Ex: "Lua.styles_mission = 3" -> "3rd Mission: Random Subtitle"`

`5. Renames "Mission" of Mission Header -----> Lua.styles_missiontag` <br />
`Ex: "Lua.styles_missiontag = Objective:" -> "1st Objective: Random Subtitle"`

***

### Adventure Style Custom Ranking through level header

These options allow you to set score requirement of individual ranks. They are not automatic, therefore you have to set all of them.

`Lua.styles_ranks_a` <br />
`Lua.styles_ranks_b` <br />
`Lua.styles_ranks_c` <br />
`Lua.styles_ranks_d` <br />

***

### API Hooks

These hooks allow you to add behaviors in events. Similar to SRB2's own Hooks but with little bit more steps.
We will use AddonLoaded hook to load all necessary functions and to check if styles were loaded.

Styles Globals:

```
Style_AdventureVersion
Style_DimpsVersion
Style_ClassicVersion
Style_Pack_Active
```

Syntax:

```
   API_module:event(string hooktype, function f {(any: args)}, any: specifics)
```

Setup Example:

```lua

local check_styles = true 

addHook("AddonLoaded", function()
 if check_styles and Style_Pack_Active and Style_AdventureVersion > 3250 then -- checks if adventure style is loaded
   local API_module = tbsrequire("styles_api") -- Gets API module

   -- Hooks function to the event.
   API_module:event("TallySetup", function(player)
     player.rings = 0
     print("lmao")
   end)  

   --- ... more events

   check_styles = nil -- confirms styles got loaded, no need to go through this code block again
 end
end)

```

WIP: Descriptions will come later. Discussion on how to involve hooks too.

```lua
--
-- TALLY SCREEN
--

"TallySetup" 
-- At tally setup  
-- func: (player_t player) 

-- specified (string player_skin)

-- snippet:

API_module:event("TallySetup", function(player)
   player.rings = 0
end, "sonic")  

"TallyEnd"   
-- At tally's end  
-- func: (player_t player) 

-- specified (string player_skin)

-- snippet:

API_module:event("TallyEnd", function(player)
   player.rings = 0
end, "sonic")

"TallySkip"  
-- At tally's skip 
-- func: (player_t player) 

-- specified (string player_skin)

-- snippet:

API_module:event("TallySkip", function(player)
   player.rings = 0
end, "sonic")

--
-- MONITORS
--

"MonitorSpawn" 
-- When monitor spawns
-- func: (mobj_t mobj, mobj_t item, mobj_t caps) 

-- specified (int mobjtype)

-- snippets:

API_module:event("MonitorSpawn", function(mobj, item, caps)
   mobj.alpha = 0
end, MT_RING_BOX)

API_module:event("MonitorSpawn", function(mobj, item, caps)
   mobj.alpha = 0
end)

"MonitorDeath" 
-- When monitor breaks 
-- func: (mobj_t mobj, mobj_t item, mobj_t caps, mobj_t boxicon, mobj_t destroyer, mobj_t source) 

-- specified (int mobjtype)

-- snippets:

API_module:event("MonitorDeath", function(mobj, item, caps, boxicon, destroyer, source)
   mobj.alpha = 0
end, MT_RING_BOX)

API_module:event("MonitorDeath", function(mobj, item, caps, boxicon, destroyer, source)
   mobj.alpha = 0
end)

"MonitorLoot"  
-- When monitor spawns loot 
-- func: (mobj_t mobj, mobj_t item, mobj_t destroyer, mobj_t source) -> return bool (true: Spawns loot) 

-- specified (int mobjtype) 

-- snippets:

API_module:event("MonitorLoot", function(mobj, item, destroyer, source)
   mobj.alpha = 0

   return true
end, MT_RING_BOX)

API_module:event("MonitorLoot", function(mobj, item, destroyer, source)
   mobj.alpha = 0

   return true
end)

"MonitorRemoval" 
-- When monitor is removed 
-- func: (mobj_t mobj, mobj_t item, mobj_t caps, mobj_t destroyer) 

-- specified (int mobjtype)

-- snippets:

API_module:event("MonitorRemoval", function(mobj, item, caps, destroyer)
   print("welp")
end, MT_RING_BOX)

API_module:event("MonitorRemoval", function(mobj, item, caps, destroyer)
   print("welp")
end)

--
-- ADVENTURE STYLE ONLY HOOK
--

"RankSetup"
-- When player gets rank in intermission 
-- func: (player_t player, string rank) 

-- specified (string player_skin)

-- snippets:

API_module:event("RankSetup", function(player, rank)
   print(rank)
end, "sonic")

API_module:event("RankSetup", function(player, rank)
   print(rank)
end)

--
-- NON HOOK
--

-- Monitors also have function custom field mobj_t.styles_special_case, in which you can define special cases of the loot per monitor
-- 
-- ex. mobj.styles_special_case = encore_thinker.pop
--

-- Monitors also have function custom field mobj_t.styles_special_case, in which you can define special cases of the loot per monitor
-- 
-- ex. mobj.styles_special_case = encore_thinker.pop
--

--
-- ADVENTURE STYLE FLICKIES
--

Styles_SAFlickyList
-- List of Flickies (Global - MT_ list) - feel free to add/remove

Styles_SAFlickyData
-- Flicky Data (Global - [MT_] = {name = string, type = string enum{flight, speed, power}}) - feel free to add/remove

Styles_SAFlickyBubble
-- Spawn function for the SA1 Bubble

Styles_SAFlickyTouch
-- Touch function for the SA1 Bubble

--
-- S3K ICONS
--

S3K_graphic_lvl_icon:assign(level_string name, patch_string gfx)

```




