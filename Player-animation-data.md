# Intro

//Intro?

Each animation has a corresponding animation data resource stored within the player's `animate_sprite` node in a dictionary called `data`

## Defaults

If an animation does not have a corresponding entry in the dictionary (the name of the animation must be the same as a key in the dictionary) then the dictionary will be searched for a entry with the key default. (If one of these is not found then the game generates an effectively empty animation data resource to use as default, although there is no need to worry about this)

## Creating animation data

## Registering animation data into the dictionary

## Offsets

# Intro

Not every animation is going to have to the player start at the same relative position within the animation

For example, some might have the player starting at the left side and moving to the right or vice versa

However, if the player's sprite node was always in the same position, this would cause them to jump around as the animations change

For this reason offsets are introduced, which move the players sprite by a given amount for each animation, in order to make the player cycle through animations seemlessly

When an animation is played the current position (this position is not absolute, is it relative to the main `en_player` node) of the `animate_sprite` node is set the `offset` value of the animation that is being played. When the next `animation` is played it is then set to the `offset` value of the next animation and so on