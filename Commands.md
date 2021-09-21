# Commands

Part of the server experience in Minecraft is commands. It is where players can interact directly with the server and benefit from the external code. Most of the commands in this plugin are quality of life, while others are for moderation and keeping the server in a healthy state. The implementation of each commands varies widely. Some command classes are huge and some are small, depending on how hard the task was. Here's the full list of commands and a brief description of what each one does so reading through the repository is easier.


## Commands List
* **AdminGUICommand** (Opens the "main menu" GUI for admins)
* **BackCommand** (Enables teleportation back to the previous death. Only works once. Calls a Bukkit event, which the DeathBackListener listens for and executes the logic)
* **ClearChatCommand** (Enables Admins to clear the chat to keep it clean and safe)
* **ClearInventoryCommand** (Admins can clear either their own inventory or someone else's for convenience)
* **CommandSpyCommand** (Sends all command usage from the server to admins if toggled)
* **CreativeCommand** (Simple command to switch to creative mode)
* **DirectMessageCommand** (Command to send a private message to another player. Can be used by everyone)
* **DiscordCommand
