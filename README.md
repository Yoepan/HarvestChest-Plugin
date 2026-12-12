# HarvestChest

HarvestChest adds a craftable chest that collects nearby item drops as you farm, mine, or chop wood. Put a sample item in the top-left slot to choose what it collects. Matching drops go straight into the chest, while other drops stay on the ground.

## Requirements

| Paper version | Java |
| --- | --- |
| 1.21.11 | 21 |
| 26.1.2, 26.2, and 26.3+ | 25 |

Paper 26.1.1 was checked on an alpha build only. No additional plugins are needed for the default item-based upgrades. For upgrades paid with in-game money, use **Vault** and a **Vault-compatible economy plugin**.

Keep Paper's `hopper.disable-move-event` at its default of `false` so HarvestChest can block hopper transfers into or out of its own chests. This does not stop hoppers from working with ordinary chests.

## Install and craft

1. Stop your server, place the JAR in the `plugins` folder, and restart.
2. In a crafting table, put one chest directly above one hopper. Take the **Harvest Chest (Lv.1)** and place it where you want to collect drops.
3. Put a sample item in the top-left slot. For example, use wheat to collect wheat while leaving seeds on the ground.
4. Sneak-right-click the chest with an empty hand to open **Chest Settings**. You can also stand within range of your chest and run `/hc`.

## Collection and access

- **Change the filter:** Swap the sample item to collect something else, or remove it to pause collection. A floating item above the chest shows the active filter.
- **Check the range:** Right-click a placed Harvest Chest to briefly see its collection area. The range extends in all directions.
- **Share the chest:** Trusted players can open it by default. They cannot change the filter unless you give them **Filter Edit** permission. You can turn trusted access off without clearing the list.
- **Move the chest:** Empty it before breaking it as the owner to keep its current level. Harvest Chests do not merge into double chests. If one fills up, items that do not fit drop normally.

## Upgrades

Upgrade one level at a time in Chest Settings. Server owners can change upgrade prices and collection ranges.

| Level | Default range from the chest | Inventory slots |
| --- | ---: | ---: |
| 1 | 6 blocks | 27 |
| 2 | 10 blocks | 27 |
| 3 | 13 blocks | 27 |
| 4 | Same as Level 3 | 54 |

Level 4 gives you double-chest space without taking up a second block. The top-left slot still acts as the filter.

## Commands and permissions

`/hc` is short for `/harvestchest`.

| Command | What it does | Who can use it |
| --- | --- | --- |
| `/hc settings` | Opens Chest Settings for a nearby chest you own. | Chest owner |
| `/hc trust <player>` | Gives a player Storage Access. Filter Edit starts off. | Chest owner |
| `/hc untrust <player>` | Removes that player's access. | Chest owner |
| `/hc help` | Shows available commands. | Everyone |
| `/hc reload` | Validates and reloads `config.yml`. | Console or `harvestchest.admin.reload` |

## Configuration

Edit `plugins/HarvestChest/config.yml`, then run `/hc reload`.

- **`placement-limits`:** Set how many chests a player can place. The default is one; you can set higher limits with permissions.
- **`levels`:** Adjust the collection range and the cost of each upgrade.
- **`upgrade-payment-mode`:** Use `ITEM` for item costs or `MONEY` for Vault economy.
- **`collect-non-player-drops`:** Allows collection from supported piston and water farms that can be linked to the chest owner. Unrecognized sources and TNT drops are not collected.

The [server setup guide](docs/server-setup.md) covers Java, optional dependencies, and the Paper hopper setting.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The chest does not collect items | Check that Collection is on, that the sample matches the drop, and that you are within range. |
| A hopper can move items into or out of a Harvest Chest | Check that Paper's `hopper.disable-move-event` is still `false` for that world. |
| Money upgrades do not work | Confirm Vault and an economy plugin are both running and that payment mode is `MONEY`. |
| The plugin does not load | Check your Paper and Java versions, then look for the HarvestChest startup error in `logs/latest.log`. |

## Support and license

[Open an issue](https://github.com/Yoepan/HarvestChest-Plugin/issues) with your HarvestChest, Paper, and Java versions, steps to repeat the problem, and what you expected to happen. Remove any secrets before sharing logs.

This repository is for documentation and issue tracking. It does not contain the plugin source code or JAR. [All Rights Reserved.](LICENSE)
