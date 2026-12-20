# The Sloooooow Grind · August 2026 coffee bar sign

Open the [VCarve project](Asset%201%2000%20setup.crv) to revisit the original sign layout and toolpaths. Use the [SVG](slow-grind-2026-08-burning-man-sign-knockout.svg) to reuse the artwork. The right mug’s handle is a transparent knockout in the SVG. The original VCarve project and ShopBot exports are unchanged.

## ShopBot files

These [archived exports](shopbot/) document the original job. The table describes the geometry in each file. It does not establish a cutting sequence.

| File | What it contains |
| --- | --- |
| [Sign 00 Multi.sbp](shopbot/Sign%2000%20Multi.sbp) | Three pocketing stages that leave the mugs, handle, and lettering raised. |
| [Sign 00 Circle.sbp](shopbot/Sign%2000%20Circle.sbp) | Both a circular profile and a square outline. |
| [cutout square.sbp](shopbot/cutout%20square.sbp) | A later square outline with additional cuts extending to the sheet edges. |
| [holes.sbp](shopbot/holes.sbp) | Six hole positions. Their purpose and orientation are unconfirmed. |

**Before reusing the files**, review the overlapping square outlines and the tool assignments. The pocketing file assigns tool 1 to a 1/8-inch flat end mill. The profile and hole files assign tool 1 to a 3/8-inch compression cutter.

The VCarve project’s embedded preview and toolpath names confirm the mug design, circle, and square. Whether the project includes the later square edits and six holes is unverified.

![The pocketed mug design on the left and the overlapping square profiles, circle, and six hole centers on the right](slow-grind-sign-toolpaths.png)

[Coffee bar build guide](../) · [Burning Man logos](../../logos/2026-08-burning-man/) · [Project home](../../)
