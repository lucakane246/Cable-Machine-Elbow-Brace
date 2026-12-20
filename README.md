# Cable-Machine Elbow Brace

A compact, strap-on elbow pad for cable-machine arm training. It lets you brace your elbow against the cable tower's frame bar, so the elbow acts as a fixed pivot for both curls and pushdowns. The final design is made up of a Velcro strap and three 3D printed parts: a rigid PETG shell, a soft TPU cushion and a firm TPU pad that contacts the bar.

Project page: https://lucakane246.github.io/#elbow-brace

| | |
|---|---|
| **Context** | Pulsar Design Team |
| **My role** | Requirements, design direction and feedback, SOLIDWORKS assembly, sourcing, fabrication and testing |
| **Modeling** | Modeled in SOLIDWORKS, formatted to STL for printing |
| **Materials** | PETG shell, TPU 95A cushion and bar pad, Modified Wrist-Wrap, Velcro tape |

## Print files

Print-ready STLs for the shell, cushion and bar pad are in [`stl/`](stl/), with print settings and assembly notes in [`stl/PRINT_SPECS.txt`](stl/PRINT_SPECS.txt).

## Problem and requirements

**Purpose:** No gym attachments currently on the market stabilize the arm for both elbow extension and elbow flexion. These two movements are often done in tandem during a workout, 'super-setting'. Cable curls and pushdowns isolate the arms best when the upper arm stays still, but a cable tower gives the elbow nothing to brace against, so it drifts and the shoulder takes over part of the work. The goal was to create a piece of equipment that allows the cable tower to work as a stabilizer for the arm.

![The finished brace: printed shell and bar pad with the wrist-wrap strap and Velcro closure](images/elbow-hero.jpg)

*The finished brace: printed shell and bar pad with the wrist-wrap strap and Velcro closure.*

1. Support the elbow so the upper arm stays fixed and the work isolates elbow flexion and extension.
2. Brace against the machine's metal frame or bar comfortably.
3. Comfortable, lightweight, and not much bigger than the contact pad itself.
4. One Velcro strap that wraps the arm and folds back on itself. Strap must also allow arms of different circumference to use the attachment.
5. Aside from the strap, parts must be printed in cheap, easy, 3D printing filament.

## Design iterations

Each iteration came from direct feedback on how the brace would actually be used in the gym.

| Version | Concept | Why it changed |
|---|---|---|
| v1: Tower clamp | Two-piece clamp bolted around the cable-tower post, with a pivoting clevis for 0°, 15° and 30° pad tilt (M10 pivot, detent pin) and a full elbow cradle | Too complex and overbuilt. The goal was a simple pad that pushes on the bar, not a machine-mounted fixture |
| v2: Wearable pad | Single PETG shell strapped to the back of the arm, with a raised bearing block and centering channel | Not enough padding, and unclear how it attached |
| v3: Padded, two straps | 12 mm cushion liner with a retaining rim, side strap tabs and a TPU bar pad | Too large, wrapped too far around the arm, and needed two straps |
| v4: Compact, one strap | Shallow 30° saddle sized to a 16.25 in flexed arm plus 6 mm, one strap through two tabs | Final concept, compact. |
| v4.1: Print-ready | 45° chamfers under tabs, rim and pocket; cushion redesigned to print flat and bend into the shell using kerf slots | A curved TPU cushion couldn't print, and the shell had overhangs |
| v4.2: Soft by geometry | Cushion rebuilt from 0.9 mm wavy walls on a 1.2 mm skin; bar pad stays solid | The first printed cushion came out rock-hard, most likely from high infill, redesigned to ensure soft cushioning for user comfort |
| v4.3: Final print files | Cushion resized to 68.8 × 99.9 × 12.0 mm and bar pad to 47.4 × 79.4 × 8.0 mm | Final dimensions for the released STLs |

![v1: post clamp with a tilting pad](images/elbow-v1.jpg)

*v1: post clamp with a tilting pad.*

![v2: single PETG shell strapped to the back of the arm, with a raised bearing block that presses on the bar](images/elbow-v2.jpg)

*v2: single PETG shell strapped to the back of the arm, with a raised bearing block that presses on the bar.*

![v3: padded liner and two straps](images/elbow-v3.jpg)

*v3: padded liner and two straps. Too large.*

![v4: final compact pad on a 16](images/elbow-final.jpg)

*v4: final compact pad on a 16.25 in arm with a single strap; the back view shows the bar pad.*

![v4](images/elbow-kerf.jpg)

*v4.1: flat-print cushion with kerf slots bends to the shell curve.*

![v4](images/elbow-v42.jpg)

*v4.2: wavy-wall cushion, soft at any infill. The ribbed bar pad at right was later replaced by a solid one.*

## Final design

### CAD assembly

Views of the SOLIDWORKS assembly.

![Assembly, front view](images/elbow-cad-assembly-front.jpg)

*Assembly, front view: PETG shell with the TPU bar pad in its pocket and the two strap tabs.*

![Assembly, side view](images/elbow-cad-assembly-side.jpg)

*Assembly, side view: TPU cushion on the arm side, shell in the middle, bar pad on the back.*

![Exploded view](images/elbow-cad-exploded-1.jpg)

*Exploded view: wavy-wall TPU cushion, PETG shell and solid TPU bar pad.*

![Exploded side view](images/elbow-cad-exploded-2.jpg)

*Exploded side view showing the cushion bent to the shell's 30° saddle curve.*

### Printed parts

![Printed parts, disassembled (front)](images/elbow-parts-front.jpg)

*Printed parts, disassembled (front)*

![Printed parts, disassembled (back)](images/elbow-parts-back.jpg)

*Printed parts, disassembled (back)*

| Part | Material | Print size (mm) | Print settings |
|---|---|---|---|
| Shell | PETG | 115.2 × 35.1 × 108.0 | Elbow end down, 4 walls, 40% gyroid, 5 mm brim |
| Cushion | TPU 95A | 68.8 × 99.9 × 12.0 | Flat, skin on the bed, 2 walls; infill doesn't matter. 20–30 mm/s |
| Bar pad | TPU 95A | 47.4 × 79.4 × 8.0 | Flat, channel up, 100% infill so it stays firm |
| Strap | 18 in wrist wrap, modified | N/A | Not printed. One end sewn around itself through the shell opening; original Velcro replaced with sewn-on Velcro tape. Trimmed to size. |

## Engineering decisions

| Decision | Reasoning |
|---|---|
| Material selection | *The shell was made with PETG due to its reliable and cheap printing, as well as it's rigid properties. Functionality and durability was the concern here.<br>*The cushion was printed in 95A TPU with 2 walls and 15% infill due to it's soft, cushioning properties. User comfort was the concern here.<br>*The bar contact pad had to be rigid and very durable, so we decided on 95A TPU with 100% infill, as PETG would've been too hard and slippery against the steel bar, letting the pad slide and scratch the machine. |
| Mechanical design | *The shell is a shallow 30° saddle on the back of the arm instead of a full cuff, so it stays small, light and needs only one strap. Simplicity and weight were the concern here.<br>*The cushion uses thin wavy walls instead of solid TPU, so it compresses under the arm and stays soft regardless of print settings. User comfort was the concern here.<br>*The bar pad has a shallow centering channel, so it sits on round or square bars without clamping or wrapping around them. Stability on the machine was the concern here.<br>*The strap is sewn to the shell and closes with Velcro, so it can't come loose and adjusts to different arm sizes. Fit and ease of use were the concern here. |
| Sizing | *We modeled the attachment on a friend's arm. He is of average height with an above-average athletic build, which matches the assumed consumer profile. His arm measured at a circumference of 18 in. |

## Verification & Testing

Ideally, we would use sEMG electrodes on movements performed with and without the attachment to objectively measure muscle engagement in the movements intended to be performed with the attachment, however this isn't something currently in our budget. Thus, our initial testing was simply using the device and seeing if it could keep the arm stable under varying increased loads. See chart and images below.

![Start of a cable extension: elbow bent, with the brace's bar pad pressed against the cable tower](images/elbow-test-start.jpg)

*Start of a cable extension: elbow bent, with the brace's bar pad pressed against the cable tower.*

![Peak of the movement, where tension is highest: the elbow stays braced and the arm extends fully](images/elbow-test-peak.jpg)

*Peak of the movement, where tension is highest: the elbow stays braced and the arm extends fully.*

| Cable load | Elbow stable during curls? | Elbow stable during pushdowns? |
|---|---|---|
| 50 | ✅ | ✅ |
| 60 | ✅ | ✅ |
| 70 | ✅ | ✅ |
| 80 | ✅ | ✅ |

## Outcomes

### Results

| Requirement | Met? |
|---|---|
| Support the elbow so the upper arm stays fixed and the work isolates elbow flexion and extension. | ✅ |
| Brace against the machine's metal frame or bar comfortably. | ✅ |
| Comfortable, lightweight, and not much bigger than the contact pad itself. | ✅ |
| One Velcro strap that wraps the arm and folds back on itself. Strap must also allow arms of different circumference to use the attachment. | ✅ |
| Aside from the strap, parts must be printed in cheap, easy, 3D printing filament. | ✅ |

### Future Directions

- Adding a cuff, for direct attachment to the cable stack, not requiring an additional gym attachment such as a bar or a d-handle.
- Adding a small rep counting device, working by tracking location displacement from the start of the set, and counting a rep whenever location is displaced a fixed # of mm.

### Costs

| Item | Used for | Cost |
|---|---|---|
| PETG filament | Shell | $0 (included in COE budget) |
| TPU 95A filament | Cushion and bar pad | $0 (included in COE budget) |
| 18 in wrist wraps | Strap | $22.14 |
| Velcro tape | Strap closure | $0 (included in COE budget) |
| Contact cement | Bonding the cushion to the shell | $12.82 |
| **Total** | - | $34.96 |
