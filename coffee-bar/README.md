# The Sloooooow Grind · Coffee bar

This two-tier plywood bar slots together by hand without glue or fasteners. The lower counter is the work surface. The raised rail is the serving surface.

**For the updated bar**, use Sheets A and B, skip the part marked `RAIL TOP` on A, and use the replacement on Sheet C. For the original bar, use all parts on A and B. If you already have the bar and only want the new top, start with Sheet C.

## Revised bar in 3D

[Interactive model (USDZ)](models/coffee-bar.usdz) · [Editable Blender scene](models/coffee-bar.blend) · [Build guide](#sheet-layouts)

The model uses the body from Sheets A and B and the deeper rail from Sheet C. The overhead view shows the two short returns at the ends of the rail. The side view shows how far it projects toward customers.

| [Working side](renderings/working-side.png) | [Customer side](renderings/front.png) |
| :---: | :---: |
| <img src="renderings/working-side.png" width="380" alt="Two shelf bays and the recessed work surface below the raised rail"> | <img src="renderings/front.png" width="380" alt="Closed front panel with exposed plywood tabs under the serving rail"> |
| [Overhead](renderings/top.png) | [Side profile](renderings/profile.png) |
| <img src="renderings/top.png" width="380" alt="Sheet C rail with a deep center and two rounded returns"> | <img src="renderings/profile.png" width="285" alt="Serving rail projecting over the front panel and the lower work counter behind it"> |

Download the USDZ to rotate the assembled bar in Quick Look. The Blender scene includes ten separate plywood panels, four cameras, and packed wood textures. The wood grain and finish are simulated.

## Build photos

These photos show the original rectangular rail during assembly. The renderings above show the later Sheet C revision.

| [Customer side](photos/customer-side.jpg) | [Working side](photos/working-side.jpg) | [Counter detail](photos/counter-detail.jpg) |
| :---: | :---: | :---: |
| <img src="photos/customer-side.jpg" width="288" alt="Assembled front panel and side with exposed tab joints"> | <img src="photos/working-side.jpg" width="288" alt="Open shelves and working counter during sanding"> | <img src="photos/counter-detail.jpg" width="162" alt="Close view of the original rail and counter slots"> |

## Sheet layouts

Each SVG is drawn at full scale on a 2,440 × 1,220 mm sheet. The thicknesses below are measurements from the original build. Left and right are as seen from behind the bar.

| Layout | Plywood | Parts |
| --- | --- | --- |
| [Sheet A](sheet-a-front-left-original-rail.svg) | 17.61–17.71 mm | Front, left side, original rail top, left shelves L1 and L2 |
| [Sheet B](sheet-b-counter-right-divider.svg) | 17.80 mm | Right side, working counter, center divider, right shelves R1 and R2 |
| [Sheet C](sheet-c-revised-rail-top.svg) | 18.05 mm | Revised rail top only |

## Rail top options

![Two rail tops at the same scale, aligned by the mounting slots. The revised top is deeper and has short side returns. Orange outlines identify the right slot.](rail-top-comparison.png)

Both rails are 1,200 mm wide. The original is 300 mm deep. The revised top is 317.5 mm deep at the center and 431.76 mm at the ends. Its five slot centers keep the same spacing, so the working counter and body drawings are unchanged.

**Check the right-hand fit.** The right side comes from Sheet B. Its tab fits a 17.90 mm slot in the original rail. The revised drawing uses 17.80 mm for all five slots, leaving no nominal clearance for a 17.80 mm tab. Measure the actual tab and check the fit on scrap before making the replacement. The SVGs preserve the original dimensions.

The [VCarve project for Sheet C](sheet-c-revised-rail-top.crv) preserves the original setup for the slots, outer profile, and separate sheet cutoff. The project refers to the revised SVG by its original name, `bar7_railtop_sheetC.svg`. The comparison image is for reference. Use the linked SVGs for dimensions.

## Assembled dimensions

| Feature | Original build |
| --- | ---: |
| Width | 1,200 mm |
| Body depth | 518 mm |
| Overall depth with the original rail | 555 mm |
| Working counter height | 915 mm |
| Raised rail height | 1,200 mm |
| Rail above the counter | 285 mm |
| Counter depth | 500 mm |
| Shelf depth | 350 mm |
| Lower and middle shelf heights | 150 and 520 mm |

The original rail projects 37 mm beyond the front. The revised profile changes the overhang, so the original overall depth applies only to the rectangular rail.

## Layout and fit

- Black outlines mark finished part edges and slots. Blue text labels the parts. Gray elements mark the sheet boundary and notes.
- Keep the sheet assignments. The original design uses 17.80 mm slots for tabs from A and 17.90 mm slots for tabs from B. Slots have 0.30 mm extra length. The revised rail has the exception described above.
- The drawings leave cutter compensation and inside corner relief to CAM. The original build notes specify inside profiles for slots, outside profiles for part outlines, and dogbones at internal slot corners. Some parts sit within about 10 mm of the sheet edge.
- The side panels differ in shelf slot width. The two right shelves flip over so their divider tabs clear the left shelf tabs. The 18 mm tabs may stand slightly proud of the plywood.

## Assembly

1. Lay the left side flat with its outside face down.
2. Insert the outer tabs of shelves L1 and L2 into the left side.
3. Lower the divider onto the shelves’ inner tabs.
4. Flip shelves R1 and R2. Insert their inner tabs into the divider with the outer tabs pointing up.
5. Fit the counter into the left side, aligning the divider tabs with the counter slots and the rear tabs with the open notches.
6. Fit the right side over the exposed tabs.
7. Stand the bar upright. Support it until the front panel is fitted.
8. Slide the front panel onto the side, counter, and shelf tabs together. This panel stiffens the bar.
9. Lower the chosen rail top onto the front and side tabs.

Reverse the sequence to pack the bar flat.

[Project home](../) · [Coffee bar sign](sign/) · [Burning Man logos](../logos/2026-08-burning-man/)
