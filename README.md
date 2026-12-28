# GuildRaid · WoW Forever

[Open GuildRaid](https://guildraid.gg/) · [Interactive preview](https://guildraid.gg/?welcome=1&lang=en) · [Aperçu en français](https://guildraid.gg/?welcome=1&lang=fr)

GuildRaid helps World of Warcraft Forever guilds prepare a raid, compare upgrades and record who received each drop. The web app is available in English and French. This public repository documents the project and its Windows releases. The application source is private.

## First raid

1. Sign in through Battle.net and choose a guild character. GuildRaid starts scanning the roster.
2. Open **Guild** to check gear, item levels and missing enchants. An empty score means that data is missing.
3. In **Raid loot**, select the players, instance and boss. Compare the recommended replacements. Relative gain measures an equipment upgrade, not DPS.
4. In **Raid planner**, an officer can create a raid, set the roster and configure soft reserves. Players can confirm or change their suggestions. Once the raid starts, officers record kills and assign drops.

## GuildRaid Companion · Windows · 1.2.1.0

[Download the optional Windows x64 client](https://guildraid.gg/GuildRaid.exe) · [Current version](https://guildraid.gg/windows-version.txt)

Only raid managers need the companion for automatic tracking. The guild follows the raid in the browser. No Docker installation required. This build is unsigned. Keep your browser and Windows security protections enabled. You can use the web app without downloading the client.

- Launch the client and choose your character in the browser. Right-click the system tray icon to change the Logs folder or pause detection.
- Enable /combatlog before the first pull. Optional /chatlog also records conversations locally. Turn it off after the raid.
- Check for updates from the tray menu. Download the new version, exit GuildRaid and replace the old executable.

## Français

Connecte-toi avec Battle.net et choisis un personnage. Dans **Guilde**, consulte les scores et les enchantements manquants. Dans **Raid loot**, sélectionne le groupe et le boss pour comparer les gains. Le **Raid planner** permet aux officiers de gérer les réservations, les victoires et les attributions.

Le client Windows est facultatif. Cette version n’est pas signée. Conserve les protections du navigateur et de Windows. Un clic droit sur l’icône près de l’heure permet de choisir le dossier Logs ou de rechercher une mise à jour.

## Data and credits

GuildRaid uses Blizzard character data, [GearScore Forever](https://www.curseforge.com/wow/addons/gearscore-forever) scoring coefficients and [GearQuest Forever](https://github.com/Henrik8210/gear-quest-forever) equipment rankings. Players do not need those add-ons to view scores. GuildRaid is an independent community project.

Please keep guild rosters, chat logs, account details and credentials out of public issues.
