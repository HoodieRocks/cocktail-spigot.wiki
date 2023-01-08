> Some examples can be found at https://github.com/Daily-Datapackers/cocktail-tester-datapack

Cocktail features many commands, some of which have a confusing syntax or are not very descriptive of how they can be used

## Cocktail

To test if Cocktail is installed correctly or check the version of Cocktail, you can do `/minecraft:cocktail`

![running /cocktail](https://user-images.githubusercontent.com/62707056/211210243-5a6757a2-6432-49de-9bfa-8e017af5d186.gif)

# Technical commands

These are commands that can be used by datapacks which supply datapackers with a new set of tools

## Random

`/rand` is a command that allows you to choose a value between 2 bounds randomly. This allows datapack developers to quickly, efficiently and easily get a random number. The random number can be retrieved using `/execute store`.

Example Usage: `/execute store result score HelloWorld random_tester run rand 1 10000`

When ran, the result is stored in a scoreboard

## Damage

`/damage` allows datapack developers and vanilla map makers to finally damage the player an *exact* amount, this works similarly to Bedrock's damage command

![running /damage](https://user-images.githubusercontent.com/62707056/211210513-3c14def2-8d8a-4462-9288-462858329d29.gif)

Example Usages: 
- `/damage @e 4.26`
- `/damage Cbble_ 6.2 FIRE`

## Velocity

![/velocity example](https://user-images.githubusercontent.com/62707056/211211275-3d0696db-961b-4df2-ba49-612d10ae0d1f.gif)

The velocity command is quite fun while still incredibly useful. The velocity command has 3 "modes"
- `relative` mode sets the velocity relative to the entity's [local coordinates](https://minecraft.fandom.com/wiki/Coordinates#Local_coordinates) (^)
- `aligned` mode sets the velocity of the entity relative to [world coordinates](https://minecraft.fandom.com/wiki/Coordinates#World_coordinates) (~)
- `scoreboard` mode is similar to aligned, but the values of the x, y and z velocities can be set with scoreboard values (fake players with names x, y and z)

Example Usage(s): 
- `/velocity aligned Notch 0 3 0`
- `/velocity relative @e[type=ArmorStand,name="CoolArmorStand"] 0 0 2`
- `/velocity scoreboard @s velocity`



## Timer

The timer command is a simple command that runs a function after a certain number of ticks. This can cut down on the clutter of scoreboard timers and in some cases, maybe faster than scoreboard timers