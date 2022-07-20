<p align="center">
	<a href="https://github.com/ApexieDevelopment/Knock"><img src="https://raw.githubusercontent.com/ApexieDevelopment/Knock/main/assets/Logo.png"></img></a><br>
	<b>The classic and fully customizable minigame fun to play for PocketMine-MP.</b>
</p>

<p align="center">
        <a href="https://poggit.pmmp.io/p/KnockbackFFA"><img src="https://poggit.pmmp.io/shield.state/KnockbackFFA" alt="Poggit Release"></a>
	<a href="https://github.com/ApexieDevelopment/Knock/releases"><img src="https://img.shields.io/github/v/tag/ApexieDevelopment/Knock?label=release&logo=github" alt="GitHub tag (latest release)" /></a>
	<a href="https://discord.gg/a75eNEAtrt"><img src="https://img.shields.io/discord/736977303539810365?label=discord&color=7289DA&logo=discord" alt="Discord" /></a>
        <a href="https://ko-fi.com/K3K25X9S1"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Ko-Fi"></a>
</p>

Since Beta 1.4, the API has been rewrote with a lot of new stuff to get the kills, the last damager and to check if an option is enabled and disabled.

### Getting the kills of a player
To get the kills of a player, you just need to use the `API::getKills` function with the player you want to get the kills from:
```php
$player = $event->getPlayer();
ItzLightyHD\KnockbackFFA\API::getKills($player);
```
You'll either get an integer value or a string value that contains "none".

### Getting the last player damager
When the player gets hit by another player, the game saves the last damager. To get the last damager, just use the `API::getLastDmg` function like shown here:
```php
$player = $event->getPlayer();
ItzLightyHD\KnockbackFFA\API::getLastDmg($player);
```
You'll either get the exact player or a string value that contains "none".

### Checking the game configuration
You might find useful to check what options are enabled and what aren't. All the functions return a bool value, so you should check if the function returns either true or false.
These are the following functions:
- `API::isMassiveKnockbackEnabled` -> Checks if the massive knockback option is enabled
- `API::isBowEnabled` -> Checks if the bow is enabled
- `API::isSnowballsEnabled` -> Checks if the snowballs are enabled
- `API::isLeapEnabled` -> Checks if the leap is enabled
- `API::isDoubleJumpEnabled` -> Checks if double jump is enabled