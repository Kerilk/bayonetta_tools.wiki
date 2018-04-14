Files ending with a .wmb extension are model files. They can be opened with [Bayonetta 2 wmb.bt](https://github.com/Kerilk/bayonetta_tools/blob/master/binary_templates/Bayonetta%202%20wmb.bt), [Bayonetta WiiU wmb.bt](https://github.com/Kerilk/bayonetta_tools/blob/master/binary_templates/Bayonetta%20WiiU%20wmb.bt) and [Bayonetta wmb.bt](https://github.com/Kerilk/bayonetta_tools/blob/master/binary_templates/Bayonetta%20wmb.bt).

These files contain vertexes, bone structure (with a bone map), materials information and meshes for a given model.

# Bayonetta 1 Mesh Arrangement/Numbering
All .WMB files for player models follow the same mesh numbering. Meshes that are not used are replaced with `dummy` to keep the numbering consistent. Each mesh number has attributes that most costumes follow (e.g. _Nun_ costume doesn't have Durga/Odette glow effects). The Default costume will be used in this example. [This link contains pictures of all meshes and their respective batches](https://imgur.com/a/lfbj6).

## Mesh 0 - Body
### body
Always shown regardless of weapons/cutscenes. It allows transparency during gameplay, but it shows transparent parts as black during cutscenes. Shadow meshes are also contained here. It loads `pl0010texA.wtb` or `pl004btexA.wtb` after summoning Wicked Weaves (applies to `pl0000`, `pl004b`, & `pl0064`).

![Mesh 0 - Body](https://i.imgur.com/AiLy73q.png)
## Mesh 1 - Beehive Hair, Ribbon, Chain, and Earrings
### hair_drill
Allows Durga/Odette effects, but also shows transparency as black during cutscenes.

![Mesh 1 - Beehive Hair, Ribbon, Chain, and Earrings](https://i.imgur.com/FR6Kb5o.png)
## Mesh 2 - Ribbon
### ribon1
No known attributes.

![Mesh 2 - Ribbon](https://i.imgur.com/2UtWoPD.png)
## Mesh 3 - Body Hair
### change_hair
Disappears before summoning Wicked Weaves (applies to `pl0000`, `pl004b`, & `pl0064`).

![Mesh 3 - Body Hair](https://i.imgur.com/fVtNIKf.png)
## Mesh 4 - Breast Hair
### boin_hair
Also disappears before summoning Wicked Weaves (applies to `pl0000`, `pl004b`, & `pl0064`).

![Mesh 4 - Breast Hair](https://i.imgur.com/2arl46d.png)
## Mesh 5 - Breast Cover
### boin_hair2
Hidden when not summoning Wicked Weaves (applies to `pl0000`, `pl004b`, & `pl0064`). Allows Durga/Odette effects.

![Mesh 5 - Breast Cover](https://i.imgur.com/jczSXzQ.png)
## Mesh 6 - Side Bangs
### front_hair_ura
Allows Durga/Odette effects.

![Mesh 6 - Side Bangs](https://i.imgur.com/e6E3gcS.png)
## Mesh 7 - Back Hair
### back_hair_ura
Allows Durga/Odette effects.

![Mesh 7 - Back Hair](https://i.imgur.com/tl5i7O6.png)
## Mesh 8 - In-game Face and Eyes
### face_game
Shown during normal gameplay, and hidden during cutscenes. Typically uses bones `3` - `6`.

![Mesh 8 - In-game Face and Eyes](https://i.imgur.com/7aGTwFN.png)
## Mesh 9 - In-game Eyeshadow, Eyebrows, & Eyelashes
### eye_kage_game
Also shown during normal gameplay, and hidden during cutscenes. Uses bone `6` only.

![Mesh 9 - In-game Eyeshadow, Eyebrows, & Eyelashes](https://i.imgur.com/w3WXAqC.png)
## Mesh 10 - Cutscene Face, Mouth, & Eyes
### face_event2
Shown during cutscenes, and hidden during normal gameplay. Typically uses global bones `197` - `257`.

![Mesh 10 - Cutscene Face, Mouth, & Eyes](https://i.imgur.com/fYDsDSq.png)
## Mesh 11 - Cutscene Eyeshadow, Eyebrows, & Eyelashes
### eye_kage_event1
Also shown during cutscenes, and hidden during normal gameplay. Typically uses global bones `197` - `257`.

![Mesh 11 - Cutscene Eyeshadow, Eyebrows, & Eyelashes](https://i.imgur.com/w3WXAqC.png)
## Mesh 12 - Extra Back Hair
### hair_drill3
Allows Durga/Odette effects.
BEWARE: Normals are reversed on this mesh.

![Mesh 12 - Extra Back Hair](https://i.imgur.com/NQUXoTZ.png)
## Mesh 13 - Front Bangs
### front_hair_omote
Allows Durga/Odette effects.

![Mesh 13 - Front Bangs](https://i.imgur.com/VgZ8zP6.png)
## Mesh 14 - Chains & Emblems
### chain
Disappears before summoning Wicked Weaves (applies to `pl0000`, `pl004b`, & `pl0064`).

![Mesh 14 - Chains & Emblems](https://i.imgur.com/EZMByvV.png)
## Mesh 15 - Trapezoid
### glass_renz
No known attributes.

![Mesh 15 - Trapezoid](https://i.imgur.com/BsjFU0V.png)
## Mesh 16 - Right Cutscene Hand / Mesh 17 - Left Cutscene Hand
### R_hand_0 / L_hand_0
Used during cutscenes. Hides during gameplay.

![Mesh 16 - Right Cutscene Hand](https://i.imgur.com/KsKo4Ho.png)![Mesh 16 - Left Cutscene Hand](https://i.imgur.com/wnwtoIZ.png)
## Mesh 18 - Right Handguns Hand / Mesh 19 - Left Handguns Hand
### R_hand_1 / L_hand_1
Used when Handguns are equipped or when not holding anything.

![Mesh 18 - Right Handguns Hand](https://i.imgur.com/dtYcTJu.png)![Mesh 19 - Left Handguns Hand](https://i.imgur.com/COAeXk6.png)
## Mesh 20 - Right Weapons Hand / Mesh 21 - Left Weapons Hand
### R_hand_2 / L_hand_2
Used by all weapons except Shuraba & Kulshedra.

![Mesh 20 - Right Weapons Hand](https://i.imgur.com/of2cIvb.png)![Mesh 21 - Left Weapons Hand](https://i.imgur.com/YV5wRKb.png)
## Mesh 22 - Right Shuraba & Kulshedra Hand / Mesh 23 - Left Shuraba Hand
### R_hand_3 / L_hand_3
Right hand is used by Shuraba & Kulshedra, Left hand is used by Shuraba only.

![Mesh 22 - Right Shuraba & Kulshedra Hand](https://i.imgur.com/OJQhU9R.png)![Mesh 23 - Left Shuraba Hand](https://i.imgur.com/IF9IPDs.png)
## Mesh 24 - Shoes
### boots
Used by Odette. Hides itself when Odette is equipped.

![Mesh 24 - Shoes](https://i.imgur.com/lYJQblc.png)
## Mesh 25 - Umbran Watch
### watch
Visible during gameplay, also used during cutscenes. Disappears when Jeanne steals this.

![Mesh 25 - Umbran Watch](https://i.imgur.com/IrdXycG.png)
## Mesh 26 - Gem
### juwel
Visible during gameplay, also used during cutscenes. Disappears when Jeanne holds it after Isla Del Sol fight.

![Mesh 26 - Gem](https://i.imgur.com/DIU6uNb.png)
## Mesh 27 - Mole Cover
### hokuro_cover
Disappears during cutscenes.

![Mesh 27 - Mole Cover](https://i.imgur.com/ZSLx3Sc.png)
## Mesh 28 - Glasses
### glass

![Mesh 28 - Glasses](https://i.imgur.com/rob0vHM.png)
## Mesh 29 - Lenses
### glass_renz1

![Mesh 29 - Lenses](https://i.imgur.com/1Tshyf6.png)

# Bayonetta 1 Bone Structure
It has to be noted that in Bayonetta several model share the same animations. For this to work, models need to share a common basic skeleton and motions need to be able to reference it. In model files, bones are numbered from ```0``` to ```bone_count - 1```. Thus in order to have a common numbering between animation swappable model a translation table is provided in each model. Bone numbers inside a model will be called local bone indexes or local bone numbers, and bone numbers shared between models will be called global bone indexes or global bone numbers.

The mapping between the local and global bone numbers can be obtained, for a given model, by the [get_bone_map.rb](https://github.com/Kerilk/bayonetta_tools/blob/master/get_bone_map.rb) command.

