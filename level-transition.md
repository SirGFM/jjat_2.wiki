# Level transition

Level transition happens on 2 occasions:

* when either player dies and the last checkpoint is loaded
* when a "loadzone" is hit by both players (at the same time)

Whenever any of those are triggered, the following gets executed:

1. Store the name of the next level
2. Switch to the level transition state
3. Position the transition effect just outside view
4. Store the players' current position (to properly tween it)
5. Move the transition effect into view
6. Move both players to the center of the screen
7. Load the new level and re-center the players
8. Move both players to the target position
9. Move the transition effect away from the screen
10. Manually set the new state to playstate, to avoid re-loading the first level
11. Manually set both players' position, to fix any error caused by the
  interpolation


## Difference between loadzones and checkpoints

When a level transition is triggered toward a checkpoint, the target position is
absolute. However, when it's triggered from a loadzone, the players' relative
position must be kept. Without this, it would be impossible to keep carrying a
player through a level transition.

Therefore, the target position is calculated into an offset from the players'
source position.


## loadzone objects

Loadzones are triggers of type `loadzone`. This objects requires the following
attributes:

* `dest`: Name of the level loaded when this loadzone is hit
* `dir`: Direction of the level transition; Is the same as the loaded level
  direction relative to the current one (one of: up, down, left or right). As
  confusing as it may seem, the transition effect initially moves on the
  opposite direction!
* `tgt_x`: Target horizontal position within the loaded level, in tiles
* `tgt_y`: Target vertical position within the loaded level, in tiles

The target position must be carefully adjusted based on the transition's
direction. It must represent the edge of the object, within screen space. This
means that the following is usually true for directions:

* up: `(horizontal_position, map_height - 1)`
* down: `(horizontal_position, 0)`
* left: `(map_width - 1, vertical_position)`
* right: `(0, vertical_position)`

These objects usually have 4 tiles in a given orientation and as many as
necessary on the other. 2 of those tiles are kept off screen and the other two
are within view. This means that a map may have more than one disjointed exit
that is enclosed by the same loadzone. This allow players to leave through
seemingly separated exits (seem on the first few levels).


## invisible_wall objects

To avoid entities to fall off stage when moving to the edge of a level (e.g., if
a player arrives earlier than the other to a loadzone) a special trigger is
used.

Those objects are of type `invisible_wall` and they don't have any attributes.
They behave as walls that can't be targeted by the teleporter.


## Note about step 7

When a level transition ends, the new position may be outside the previous
camera position.

Therefore, after loading the stage (but before rendering that frame), the
players' position is set to the target position, the camera is reset to the
players and the players are placed once again at the center of the screen.

This isn't noticeable by the user, since the relative position between the
players and the screen is kept. However, this brings the target position into
view, making the second movement of the players to happen within the camera.
Otherwise, if a loadzone were on the right edge of a map, the players could end
up moving too far to the left, leaving the screen.

