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
Disappears in Chapter XV: A Tower To Truth.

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

## Animation Relevant Bones and Their Description

The following table will describe each bones involved in animation. This table is a WIP as bones that are used to attached other objects are not fully understood yet. The end of the list (bone 197 and onward) are dedicated to the cutscene head animation.

| Global Bone Number | Bone Description |
| ------------------ | ---------------- |
| 0 | base bone |
| 1 | base of body|
| 2 | middle of belly |
| 3 | top of belly |
| 4 | base of game neck |
| 5 | middle of game neck |
| 6 | base of game head |
| 7 | right clavicle |
| 8 | right shoulder |
| 9 | right shoulder second bone |
| 10 | right elbow |
| 11 | right wrist |
| 12 | right wrist second bone |
| 13 | left clavicle |
| 14 | left shoulder |
| 15 | left shoulder second bone |
| 16 | left elbow |
| 17 | left wrist |
| 18 | left wrist second bone |
| 19 | hip |
| 20 | right hip joint |
| 21 | right knee |
| 22 | right ankle |
| 23 | right foot |
| 24 | left hip joint |
| 25 | left knee |
| 26 | left ankle |
| 27 | left foot |
| 28 | breast bone |
| 29 | right elbow second bone |
| 30 | middle of rigth forearm |
| 31 | left elbow second bone |
| 32 | middle of left forearm |
| 33 | right hip joint second bone |
| 34 | right knee second bone |
| 35 | left hip joint second bone |
| 36 | left knee second bone |
| 37 | right thumb metacarpal |
| 38 | right thumb first phalanx |
| 39 | right thumb second phalanx |
| 40 | right index finger metacarpal |
| 41 | right index finger first phalanx |
| 42 | right index finger second phalanx |
| 43 | right index finger third phalanx |
| 44 | right middle finger metacarpal |
| 45 | right middle finger first phalanx |
| 46 | right middle finger second phalanx |
| 47 | right middle finger third phalanx |
| 48 | right ring finger metacarpal |
| 49 | right ring finger first phalanx |
| 50 | right ring finger second phalanx |
| 51 | right ring finger third phalanx |
| 52 | right little finger metacarpal |
| 53 | right little finger first phalanx |
| 54 | right little finger second phalanx |
| 55 | right little finger third phalanx |
| 56 | left thumb metacarpal |
| 57 | left thumb first phalanx |
| 58 | left thumb second phalanx |
| 59 | left index finger metacarpal |
| 60 | left index finger first phalanx |
| 61 | left index finger second phalanx |
| 62 | left index finger third phalanx |
| 63 | left middle finger metacarpal |
| 64 | left middle finger first phalanx |
| 65 | left middle finger second phalanx |
| 66 | left middle finger third phalanx |
| 67 | left ring finger metacarpal |
| 68 | left ring finger first phalanx |
| 69 | left ring finger second phalanx |
| 70 | left ring finger third phalanx |
| 71 | left little finger metacarpal |
| 72 | left little finger first phalanx |
| 73 | left little finger second phalanx |
| 74 | left little finger third phalanx |
| 78 | hair portal attach?, glasses attach, middle of head |
| 107 | right butterfly shadow wing |
| 108 | left butterfly shadow wing |
| 197 | base of cutscene neck |
| 198 | middle of cutscene neck |
| 199 | base of cutscene head |
| 201 | attach of jaw |
| 202 | throat |
| 203 | chin |
| 204 | upper lip |
| 205 | upper lip middle left |
| 206 | upper lip left corner |
| 207 | lower lip left corner |
| 208 | lower lip left middle |
| 209 | lower lip center left |
| 210 | lower lip center |
| 211 | upper lip middle right |
| 212 | lower lip right corner |
| 213 | upper lip right corner |
| 214 | lower lip right middle |
| 215 | lower lip center right |
| 216 | top of nose bridge |
| 217 | between chin and lips |
| 218 | left cheek |
| 219 | left lower cheek |
| 220 | left cheekbone |
| 221 | left jaw joint |
| 222 | left eye upper eyelid left |
| 223 | right cheek |
| 224 | right lower cheek |
| 225 | right cheekbone |
| 226 | right jaw joint |
| 227 | left eye top eyelid center |
| 228 | left eye left corner |
| 229 | left eye bottom eyelid left |
| 230 | left eye bottom eyelid right |
| 231 | right eye top eyelid center |
| 232 | right eye right corner |
| 233 | right eye bottom eyelid right |
| 234 | right eye bottom eyelid left |
| 235 | bottom of forehead |
| 236 | left eyebrow right |
| 237 | left eyebrow center |
| 238 | left eyebrow left |
| 239 | right eyebrow left |
| 240 | right eyebrow center |
| 241 | right eyebrow right |
| 242 | left eye |
| 243 | right eye |
| 244 | throat |
| 245 | attach tongue |
| 246 | middle tongue |
| 252 | nose |
| 253 | between nose and upper lip |
| 254 | left eye upper eyelid right |
| 255 | tip of tongue |
| 256 | right eye upper eyelid right |
| 257 | right eye upper eyelid left |
