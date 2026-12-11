# Server setup

## Requirements

- This build is for Paper. It was checked on Paper 1.21.11, 26.1.2, 26.2, and 26.3. Paper 26.1.1 was checked on an alpha build only.
- Use Java 21 for Paper 1.21.11 and Java 25 for the Paper 26.x builds listed above.
- No extra plugins are needed for the default, item-based upgrade mode. To pay for upgrades with in-game money, install Vault and a Vault-compatible economy provider, then set `upgrade-payment-mode` to `MONEY`.

## Prevent hopper transfers

Leave Paper's `hopper.disable-move-event` at its default of `false`. This lets HarvestChest block hopper transfers involving a Harvest Chest. It does not disable hoppers or change how they work with ordinary chests.

## Common fixes

- **Nothing is collected:** Check that collection is on, the top-left slot holds a matching sample, and the drops are within the chest's range.
- **The chest is full:** Items that cannot fit drop normally.
- **Commands:** Use `/hc` near a chest to open its settings, or `/hc help` to see your available commands.

For unresolved problems, [open an issue](https://github.com/Yoepan/HarvestChest-Plugin/issues). Include relevant logs only, and redact private information.
