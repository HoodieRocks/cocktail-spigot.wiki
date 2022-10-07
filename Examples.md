> Some examples can be found at https://github.com/Daily-Datapackers/cocktail-tester-datapack

# Examples of commands

Cocktail features many commands, some of which have a confusing syntax or are not very descriptive of how they can be used

## Diagnostic commands
These are commands that test or verify that many parts of Cocktail are running correctly or using the right version.

### Test
To test if Cocktail is installed correctly, you can do `/minecraft:test` if it shows up and runs, congrats! You have correctly installed Cocktail
### CTVersion
Sometimes when you don't know the version or don't have access to server files, you want to know what version of Cocktail is being used on the server. Newer versions of Cocktail contain fancy new features which won't run on older versions of Cocktail. You can check your version of Cocktail by running `/ctversion`

***

## Technical commands

### Random
`/rand` is a command that allows you to randomly choose a value between 2 bounds. This allows datapack developers to quickly, efficiently and easily get a random number. The random number can be retrieved using `/execute store`.

Example Usage: `/execute store result score HelloWorld random_tester run rand 1 10000`
When ran, the result is stored in a scoreboard

### Damage
`/damage` allows datapack developers and vanilla map makers to finally damage the player an *exact* amount

Example Usage: `/damage @e 4.26`
When ran, every entity will take 4.26 damage


# More examples soon