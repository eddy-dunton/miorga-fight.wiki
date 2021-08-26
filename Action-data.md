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

If a transition action is present that action will be triggered immediately, regardless of that actions triggers and the rest of the transition data will be ignored. Otherwise the player will transition to the provided stance. If animate transition is set this transition will use the provided animation (ex. a player might go low -> action -> transition -> high). If animate transition is not set then the player will instantly end up at the transition stance, regardless of the transition animation (ex. low -> action -> high). If no transition stance is set then the player will return to the stance the action was called from

The use of action specific transition animations is now discouraged in favour of simply appending these to the end of their action's animations. They may still be necessary if the action and transition animations have signicantly different framerates

**Transition**

The transition animation

**Transition To**

Transition stance

**Animate Transition**

Whether the transition should be animated or not

**Transition Action**

An action to be performed instead of a transition

# Attacks

The following attributes are specific to attacks:

**Hitbox**

The hitbox of the attack, this is used to calculate whether the attack hit or not

**Hitbox Offset**

Offset of for the hitbox, this is relative to the position of the player's sprite, thus this action's animation's offset will also have to be taken into account

The hitbox is effectively placed at: `player position + attack animation offset + hitbox offset`

**Hitframe**

Frame of the attack's animation when the hit calculations take place

Note that animation's start at frame 0

**Halt**

If the attack should cause the opposing player's current action to stop (and return them to their previous stance)

Obivously this requires the attack to hit and the opposing player to being performing an action at the time

**Damage**

The amount of damage inflicted by this attack

**Knockback**

The amount of knockback caused by this attack, this value is doubled and then the player is moved that number of px away from the opponent

# Overlays

The following attributes are specific to overlays

Overlays are actions which just display an animation, such as a feint. The player will continue to act as normal throughout the duration of the overlay

Overlays will not play animation's from the player's `animate_sprite` node, but instead from one of the overlay nodes, `overlay_notrack` or `overlay_track`

Each overlay animation can have individual animation data (and therefore offsets), these work much the same as with the player's animation's, however, they must be registered with the node that will be playing them

**Overlay**

Which overlay should be used, this effectively dictates whether the overlay should take into the current animation's offset or not

The animation must also be registered with the node corresponding to the selection here

`OVERLAY_TRACK` - Plays on a node which is attached directly to the player's sprite node, therefore the overlay is always played at the player node's position, this does not take into account the current animation's offset

`OVERLAY_NOTRACK` - Plays on a node which is attached directly to the player's node, therefore the overlay is always played at the player node's position, this does not take into account the current animation's offset

**Feint Sound**

Sound to be played when the action is started

**Cancel**

Whether the player's current action (assuming that this overlay was triggered from another action) should be cancelled when this overlay is started

This should be set to true for a feint

(I'm not actually a this will work properly with this set to false, it may be removed in the future)

# Parry

The following attributes are specific to parries:

**Frame start**

The animation frame which the parry will be active from

This is inclusive, if start is set to 1 then the parry will activate on the 2nd frame (which will have index 1)

Note that animation frame indexes start at 0

**Frame end**

The animation frame which the parry will be stop being active on

This is inclusive, if end is set to 5 then the parry will still be active on the 6th frame (which will have index 5)

Note that animation frame indexes start at 0

**Knockback**

Amount of knockback caused to the attacker by a successful parry

This number is doubled and then applied in px

**Hitbox**

Shape of the hitbox that this parry will use when it is active

This hitbox (with offset applied) must overlap an active attack's hitbox in order to be successful

**Hitbox offset**

Offset of for the hitbox, this is relative to the position of the player's sprite, thus this action's animation's offset will also have to be taken into account

The hitbox is effectively placed at: `player position + parry animation offset + hitbox offset`

**Success Sound**

Sound that is played when a parry is successful