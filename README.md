# GDIM 31 Final: 2D
## Devlogs
### Milestone 1
I encountered an issue whereby the Cat player was randomly entering its jumping animation while walking on the ground. After discussing it with Professor Reed, we added a debug log to the grounded code to see whether the issue resulted from the game believing the player character was no longer "grounded". After confirming this was indeed the issue, we added a composite collider to the tile grid, and changed its physics to static, which both eliminated the fine collider seems bewteen the tiles and ensured gravity wouldn't now affect them either, which resolved the issue as the player now walks across the platforms without interruption.

### Milestone 2
TODO.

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
TODO.

#### Report 2
TODO.

## Open-Source Assets
- [Interior sprites](https://rcpstd.itch.io/interior-tileset-asset-pack-16x16)
- [Ninja cat sprites](https://opengameart.org/content/cat-fighter-sprite-sheet)
- [Food sprites](https://ghostpixxells.itch.io/pixelfood)
- [More food and item sprites](https://ipixl.itch.io/pixel-art-items-part-1)