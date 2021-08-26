//Blurb about how to create and add actions to a player

# Actions

The following attributes are common to all actions:

## Trigger

These attributes control when an action is triggered, the correct input has to be pressed, when the correct animation is playing, between the correct animation frames

Some actions can only be triggered by other actions (such as a parry which is part of an attack), for these all of the trigger data can be left blank

**Trigger input**

The input that causes this action, all possible inputs can be found in `Project > Input Map`, however player identifiers (`p1_` / `p2_`) should be ommited as these are managed by the Engine

It should be noted that not all inputs can be used, for exmpale, movement and stance change inputs are caught ealier by their respective pieces of code

**Trigger animation**

This animation must be being played at the moment the trigger input is hit

**Trigger max / min frame**

Animation frames which the action can be triggered on

These are inclusive: if min / max is set to 5 then the action can be triggered on frame 5

These can be set to -1 if the action can be triggered at any point in the animation

Note that animation frame indexes start at 0

## Action behaviour

These dictate the behaviour of the action itself

**Animation**

Animation that should be played when the action is performed

For animation specific data such as hitboxes and sprite offsets, see the animation data section

**Movement**

How much the player should be moved once the action has concluded 

This value can often require some finetuning along the the action's animation's offset


## Transition

These control what happens when an action is finished (this is dictated by when its animation ends)

If a transition action is present that action will be triggered immediately, regardless of that actions triggers and the rest of the transition data will be ignored. Otherwise the player will transition to the provided stance. If animate transition is set this transition will use the provided transition (ex. a player might go low -> action -> transition -> high). If animate transition is not set then the player will instantly end up at the transition stance, regardless of what transition is set to (ex. low -> action -> high). If no transition stance is set then the player will return to the stance the action was called from.

The use of action specific transition animations is now discouraged in favour of simply appending these to the end of their action's animations. They may still be necessary if the action and transition animations have signicantly different framerates