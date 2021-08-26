# Intro

Each animation has a corresponding animation data resource stored within the player's `animate_sprite` node in a dictionary called `data`

# Defaults

If an animation does not have a corresponding entry in the dictionary (the name of the animation must be the same as a key in the dictionary) then the dictionary will be searched for a entry with the key default. (If one of these is not found then the game generates an effectively empty animation data resource to use as default, although there is no need to worry about this)

# Creating animation data

Animation data is stored in files with the following path: `/resources/animations/<player name>/<animation name>.tres`

Once a new resource (this has to done within the engine) is created the AnimationData script must be attached to it: `/src/MiorgaFight/Player/AnimationData.cs`

The project may then need to be run at least once in order to get the attributes to appear

Now when the file is selected in a editor an attributes pane should appear, allowing you to change the values associated with that animation

# Registering animation data into the dictionary

This file then has to be registered with the character's dictionary, so that the player animation node knows to associate it with a specific animation

In order to do this goto the `animate_sprite` node in the correct character and add a new key / value pair where the key is the name of the animation (as it appears at the bottom in the sprites tab), as a `string`. Then set the value to be an `object` and drag to the animation's `.tres` file into the value box. Make sure you press the add key / value pair buttom

# Offsets

Not every animation is going to have to the player start at the same relative position within the animation

For example, some might have the player starting at the left side and moving to the right or vice versa

However, if the player's sprite node was always in the same position, this would cause them to jump around as the animations change

For this reason offsets are introduced, which move the players sprite by a given amount for each animation, in order to make the player cycle through animations seemlessly

When an animation is played the current position (this position is not absolute, is it relative to the main `en_player` node) of the `animate_sprite` node is set the `offset` value of the animation that is being played. When the next `animation` is played it is then set to the `offset` value of the next animation and so on

# Hitboxes

Attack hitboxes also defined as part of the player's animation data

These are defined for each frame of the animation and are used to calculate whether attacks land or not

It is important that the size of both the `Hitbox` and `Hitbox Offset` arrays are equal to number of frames in their animation

The array index corresponds to the index of the frame that they hitbox and its offset will be used for (ex. frame 0 will use the hitbox and offset with index 0)

Hitbox offsets are done from the sprite node's position and thus relative are effectively at `player position' + `sprite offset` + `hitbox offset`. Thus hitboxes and their offsets should be calculated relative to the sprite