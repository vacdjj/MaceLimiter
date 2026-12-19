# MaceLimiter

A lightweight Minecraft plugin for **Paper / Purpur 1.21.11 (Java 21)** that controls the economy and rarity of Maces on Survival/Anarchy servers.

## Features
- **Global & Personal Limits:** Restricts total server-wide mace crafts (default: 5) and per-player crafts (default: 1) while still allowing players to loot or hold multiple maces.
- **Dynamic Counter Tracking:** Automatically decrements the global count if a mace is destroyed by lava, fire, cactus, explosions, or despawning.
- **Upgrade GUI:** Interactive inventory menu (`/macelimiter`) allowing players to buy extra personal crafting slots using Vault economy with progressive pricing.
- **Integrations:** Full support for **Vault**, **PlaceholderAPI** (`%macelimiter_global%`, `%macelimiter_player%`), and HEX color formatting.

## Build Instructions
```bash
mvn clean package
```
The compiled `.jar` will be located in the `target/` directory.
