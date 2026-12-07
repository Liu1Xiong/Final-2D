# GDIM 31 Final: 2D
## Devlogs
### Milestone 1
I encountered an issue whereby the Cat player was randomly entering its jumping animation while walking on the ground. After discussing it with Professor Reed, we added a debug log to the grounded code to see whether the issue resulted from the game believing the player character was no longer "grounded". After confirming this was indeed the issue, we added a composite collider to the tile grid, and changed its physics to static, which both eliminated the fine collider seems bewteen the tiles and ensured gravity wouldn't now affect them either, which resolved the issue as the player now walks across the platforms without interruption.

### Milestone 2
I encountered an issue where despite having written added the gameobjects for the point counter UI and linked them to the HUD, nothing was showing up or updating. I was sure at least that it wasn't a Unity scene/hiearchy issue as I had set up all my other HUD assets the same way, so I knew the issue had to be in the script itself. In the case of this issue, I also determined that it had to be either the kickable, HUD, or game controller scripts. Sure enough, I saw that there were three red lines on lines 51-52 of my HUD cs script, and after comparing it with similar lines of code on the other 2 scripts, I realized I had forgotten to add an underscore in front of "commonpointstext" as well as the other two. This meant Unity had been unable to find something under that name, as all other declarations had the correct name which was _commonpointstext. I corrected the naming conventions and this solved the issue with the UI. 

## Playtesting Reports
### Milestone 1
#### Report 1
Tested: https://aquaflora.itch.io/milestone-1
The level was insanely well decorated and was very good, it had all the animation states and all the necessary UI elements. The only issue I see is that the player seems to fall exceptionally fast, whereby the falling movement speed seems to be signifcantly faster than all other directions of movement. I don't know if this is intentional but perhaps reducing the fall speed would be best as it's quite daunting to suddenly increase speed straight downward while mid air. 

#### Report 2
Tested: https://pearl-carp.itch.io/milestone-1-2d
The level design was very colorful and good looking but had quite a few issues that contradicted the requirements of the milestone 1 rubric. Most notably, the kick hitboxes are way too big as I was able to check the green beer bottle off the checklist while standing on the platform below it, I hadn't even intended to kick the beer bottle and was actually trying to kick another item. Additionally, the player gets caught on the objects and stays in a perpetual jumping animation, this probably stems from the objects' colliders being too big. Finally, the player is able to jump while falling/midair.

### Milestone 2
#### Report 1
Tested: https://nalzaar.itch.io/gdim-31-final-2d-mile
I really liked the level design, as the room felt very complete and unique in my opinion. The biggest standout to me was the UI, which was done very well and looks really well integrated/uniform with the end screen. My few critiques are that the timer runs a bit past 1 on the endscreen and goes negative, and that not all the items are on the checklist.

#### Report 2
Tested: https://sam205.itch.io/milestone-2
I really liked the movement on this one, it felt very smooth and everything worked great between jumping around and all the colliders with the platforms. However, the hitboxes on the actual foods/items feel a bit awkward, likely because the colliders might be a bit small as sometimes kicking it front even a close distance doesn't cause it to go flying and you need to be basically standing on it to finally activate the kickable. 

## Open-Source Assets
- [Interior sprites](https://rcpstd.itch.io/interior-tileset-asset-pack-16x16)
- [Ninja cat sprites](https://opengameart.org/content/cat-fighter-sprite-sheet)
- [Food sprites](https://ghostpixxells.itch.io/pixelfood)
- [More food and item sprites](https://ipixl.itch.io/pixel-art-items-part-1)