# Troubleshooting and Q&A

`Q:` **My text editor is saying it doesn't recognize the commands! How do I fix this?**

`A:` Datapack extensions or plugins for VSCode and other text editors don't like when custom commands are used. The best way to solve this issue is ignore the commands

***

`Q:` **I get a lot of errors in the server console when using Cocktail, is it broken?**

`A:` Maybe. Most of the errors you may get are because of how Cocktail makes it's commands usable by datapacks. Bukkit/Spigot/Paper load datapacks first, then plugins. Since Cocktail hasn't been started when datapacks are loaded, Minecraft throws errors saying the commands are not found. When Cocktail successfully loads, these errors usually go away.

***

`Q:` **The errors still don't go away!**

`A:` This may be a problem with the plugin. 
- Make sure that [CommandAPI](https://github.com/JorelAli/CommandAPI/releases) is installed on your server.
- Check that `config.yml` and `reports.json` are not corrupted and correctly spaced. Both files can be located in the plugins folder under the "Cocktail" folder.
- Update Cocktail to the latest version

If none of these work to fix the errors, contact me on Discord `@Cobblestone#3544`