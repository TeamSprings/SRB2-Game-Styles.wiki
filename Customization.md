--WIP--

# Since 3.011:

## - life counters offer an option of custom icons by merely adding an image in the graphics folder in this format:
(even by additional addon)

- 1. Normal forms ----> "STYLES_\<Pack\>LIFE_"
- 2. Super forms ------> "STYLES_S\<Pack\>LIFE_"

- Replace \<Pack\> with corresponding pack index

\<Pack\> -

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

- Example: STYLES_S1LIFE_SONIC

## - Some options to customize an Adventure title card into a level header:
- 1. Ability to change title card's color ----> Lua.styles_titlecard_color
- 2. Ability to swap out "Stage: XX"----------> Lua.styles_dc_stagenum
- 3. Ability to remove extended fade ---------> Lua.styles_titlecard_nofade