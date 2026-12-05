# Touch skins

This checkout adds the first touch-control skin system for ReCompiled Steel. The setting is available at **Settings → Controls → Touch control skin** and currently offers `Default` and `Aço ciano`.

On Android the APK contains the skin's PNGs. The overlay loads the normal and pressed variants on demand and caches the textures. The original vector controls remain available, including during layout editing. The RT sprites come from the supplied Defend kit.

The complete normal/pressed mapping is also recorded in `skins/aco_ciano/skin.cfg`:

| Action | Normal | Pressed | Existing port action |
|---|---|---|---|
| A | `360_A.png` | `360_A_lit.png` | Left heavy punch |
| B | `360_B.png` | `360_B_lit.png` | Right heavy punch |
| X | `360_X.png` | `360_X_lit.png` | Left light punch |
| Y | `360_Y.png` | `360_Y_lit.png` | Right light punch |
| LB | `360_LB.png` | `360_LB_lit.png` | Dodge |
| LT | `360_LT.png` | `360_LT_lit.png` | Sway |
| RB | `360_RB.png` | `360_RB_lit.png` | Tech move |
| RT | `360_RT.png` | `360_RT_lit.png` | Block |
| Back / Start | `360_Back.png` / `360_Start.png` | matching `_lit` files | System navigation |
| D-pad | `touch_dpad_*.png` | matching `_lit` files | Taunt and menus |
| Stick | `touch_pad.png` + `touch_nub.png` | matching `_lit` files | Movement and menus |
| Settings | `touch_menu.png` | `touch_menu_lit.png` | Opens settings |
| Taunt | `touch_taunt.png` | `touch_taunt_lit.png` | D-pad taunt label/action |
