# Aether-SMP-Minecraft-Plugin-
How to use the aether SMP plugin
⚔️ AetherSMP Core

A lightweight, customizable Paper/Spigot plugin designed to add unique player abilities, custom crafting recipes, and balanced PvP mechanics to Survival Multiplayer (SMP) servers.

✨ Features

• Custom Abilities: Grant players unique passive perks or active skills tied to custom items.
• Configurable Cooldowns: Easily adjust ability cooldowns, damage multipliers, and effects in config.yml.
• Lightweight Performance: Built asynchronously where possible to keep server TPS at a steady 20.0.
• Admin Commands: Quickly reload configurations, give custom items, and manage player stats in-game.

📋 Requirements

• Server Software: Paper, Purpur, or Spigot (1.20.4 – 1.21.x)
• Java Version: Java 21 or higher

🚀 Installation

1. Download the latest AetherSMP-Core.jar from the Releases tab.
2. Place the .jar file into your server's /plugins/ directory.
3. Restart your server to generate the default config.yml and messages.yml files.
4. Customize the settings to fit your server and run /aethersmp reload.

🛠️ Building from Source

If you want to compile the plugin yourself:
bash
git clone https://github.com
cd AetherSMP-Core
./gradlew build
Use code with caution.
The compiled .jar file will be located in build/libs/.

🎮 Commands & Permissions


Command	Description	Permission
/aethersmp reload
	Reloads the plugin configuration	aethersmp.admin
/aethersmp give <player> <item>
	Gives a custom SMP item to a player	aethersmp.admin
/aethersmp stats
	View your current ability cooldowns and perks	aethersmp.user


🤝 Contributing

Contributions, bug reports, and feature ideas are always welcome!
1. Fork the repository.
2. Create a new branch (git checkout -b feature/new-ability).
3. Commit your changes (git commit -m "Add custom lightning sword ability").
4. Push to your branch (git push origin feature/new-ability).
5. Open a Pull Request.

📄 License

Distributed under the MIT License. See LICENSE for more information.
