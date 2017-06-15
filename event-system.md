# Event System

Events are objects which may be interacted with to trigger events.

Currently, only local events are implemented, so they get reset after the
players leave and get back into the previous map. However, eventually
events with persistent action shall be implemented.


## Triggering events

Events can only set and check a set of `local variables`, named from `A` to `D`.

The exact flow for triggering events is described bellow:

* At the start of every frame, all `local variables` are cleared
* During an event's `pre-update` phase, if it detects activation (e.g., by
  pressing a button, it shall set its respective `local variables`
* During an event's `post-update` phase, if the `local variable` that triggers
  an event is set, that event shall execute its action (e.g., a door opens if
  `A` is set)

This flow ensures that events that set the same variable won't conflict and try
to set and clear the variable on the same frame.

## Door events

Door events may be started opened or closed  and switches states if a set of
variables is set (going back to its original state if any of them is cleared).

This event requires the following attributes:

* `init_state`: May be either `closed` or `opened`. Defines the initial state of
  the door
* `lock_*`: Local variables that switches the door's state. Must be one of the
  local variables (i.e., a letter from `A` to `D`) and can be added more than
  once.

## Pressure Pad events

Pressure Pad events sets variables when pressed. However, as soon as the entity
pressing the pad leaves, it stops setting the variable.

This event requires the following attributes:

* `set_*`: Local variables that shall be set on press. Must be one of the local
  variables (i.e., a letter from `A` to `D`) and can be added more than once.
