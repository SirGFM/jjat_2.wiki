# Checkpoints

Checkpoints are objects that, when hit by a player, store its position and save
the game (not yet implemented!). Whenever a player dies, they get teleported
back to the last set checkpoint.


## How-to-create

Checkpoints are triggers of type `checkpoint`. It has no "sprite", as it's graphics
is placed within the tilemap itself.

Checkpoints must be placed above the ground, and the target position is 2 tiles
above the ground. I.e.:

* `tgt_x = checkpoint.x + checkpoint.w / 2`
* `tgt_y = checkpoint.y + checkpoint.h - tile.h * 2`

Note that attributes are ignored for this object!

Usually (i.e., given its current graphical depiction), checkpoints are 2 tiles
wide and 3 tiles tall.


## Inner working

Checkpoints are stored using the same structure as "loadzone" objects. Since
the level transition behaves almost identical regardless of the cause (i.e.,
loadzone or checkpoint), it was easier to use the same format and simply set a
flag whenever a checkpoint was triggered.

The only difference between triggering a loadzone and a checkpoint is the lack
of reference when setting the final position. During a loadzone level
transition, the distance between both players is maintained. However, during a
checkpoint level transition, both players have their absolute position set to
the target position.

The active checkpoint is stored on the global variable `checkpoint`, located on
`src/jjat2/static.c`. The level's name is copied into a static buffer within
`src/jjat2/checkpoint.c`, and the context's name is set to point to this buffer.
Note that this global variable is only modified within `src/jjat2/checkpoint.c`.

Whenever a checkpoint is loaded, the level transition context must be made aware
of that by setting the bit `LT_CHECKPOINT` on its `flags`.
