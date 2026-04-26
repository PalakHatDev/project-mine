
--------------------------------------
BEFORE STARTING YOUR SERVER
--------------------------------------

1. Ensure you have Java 21 installed on your system.

2. Download a 1.20.4 Paper-based server jar:
   - Recommended: Pufferfish → https://pufferfish.host/downloads
   - Alternative: Paper → https://serverjars.com

3. Place the server jar in your server root directory.

--------------------------------------
DEPENDENCIES
--------------------------------------

- TAB → https://github.com/NEZNAMY/TAB
- Citizens2 → https://ci.citizensnpcs.co/job/Citizens2/3382/

Note:
FancyNPCs is used as the primary NPC system.
Citizens2 is included only to support the
BedWars1058 cosmetics plugin.

--------------------------------------
THINGS TO EDIT / CUSTOMIZE
--------------------------------------

- Replace server IP watermarks:
  /plugins/bedwars1058/config.yml

- Configure TAB scoreboard & tablist:
  /plugins/TAB/config.yml

- Configure menus & GUIs:
  /plugins/CommandPanels/panels/*

--------------------------------------
BATTLE PASS (CYBERLEVELS)
--------------------------------------

- Battle Pass reward execution:
  /plugins/CyberLevels/rewards.yml

- Battle Pass preview menu:
  /plugins/CommandPanels/panels/battlepass.yml

Use these files to edit rewards, levels,
commands, and preview display.

--------------------------------------
COSMETICS SYSTEM
--------------------------------------

- Cosmetics access / main menu:
  /plugins/CommandPanels/panels/cosmetics.yml

- Cosmetics shop panels (same directory):

  shop.yml
  shop_glows.yml
  shop_chatcolors.yml
  shop_chatcolors_hex.yml
  shop_chatcolors_gradients.yml
  shop_chatcolors_modifiers.yml

These menus allow players to purchase
cosmetics using in-game coins.

--------------------------------------
DAILY REWARDS
--------------------------------------

- Daily rewards menu & logic:
  /plugins/CommandPanels/panels/rewards.yml

Used for daily login bonuses and reward claims.

--------------------------------------
PLUGIN USAGE INFO
--------------------------------------

Only the most important plugins are listed here:

- DecentHolograms → Leaderboards
- FancyHolograms → Welcome & NPC holograms
- FancyNPCs → NPC system
- CommandPanels → Menus & GUIs
- TAB → Scoreboard & tablist
- CyberLevels → Battle Pass system
