<p align="center">
	<a href="https://github.com/ApexieDevelopment/Knock"><img src="https://raw.githubusercontent.com/ApexieDevelopment/Knock/main/assets/Logo.png"></img></a><br>
	<b>The classic and fully customizable minigame fun to play for PocketMine-MP.</b>
</p>

<p align="center">
        <a href="https://poggit.pmmp.io/p/KnockbackFFA"><img src="https://poggit.pmmp.io/shield.state/KnockbackFFA" alt="Poggit Release"></a>
	<a href="https://github.com/ApexieDevelopment/Knock/releases"><img src="https://img.shields.io/github/v/tag/ApexieDevelopment/Knock?label=release&logo=github" alt="GitHub tag (latest release)" /></a>
	<a href="https://discord.gg/a75eNEAtrt"><img src="https://img.shields.io/discord/736977303539810365?label=discord&color=7289DA&logo=discord" alt="Discord" /></a>
        <a href="https://patreon.com/itzlightyhd"><img src="https://img.shields.io/endpoint.svg?url=https%3A%2F%2Fshieldsio-patreon.vercel.app%2Fapi%3Fusername%3DItzLightyHD%26type%3Dpatrons&style=flat" alt="Patreon"></a>
</p>

Since Beta 1.4, the API has been rewrote with a lot of new stuff to get the kills, the last damager and to check if an option is enabled and disabled.

### Getting the kills of a player
To get the kills of a player, you just need to use the `API::getKills` function with the player you want to get the kills from:

```php
$player = $event->getPlayer();
ItzLightyHD\KnockbackFFA\API::getKills($player);
```

**Still W.I.P.**