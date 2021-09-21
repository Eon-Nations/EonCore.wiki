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
* **DiscordCommand** (Sends the player a message with the current Discord invite)
* **DisposalCommand** (Opens a GUI for anyone to dump items into to be trashed for convenience)
* **EnderChestCommand** (Opens a virtual ender chest wherever a player is)
* **ExtinguishCommand** (Enables Admins to extinguish players who are burning in game)
* **FeedCommand** (Fills the player's food bar and gives saturation to imitate food behavior)
* **FixCommand** (Players can fix items in their hand or all of the items in their inventory)
* **FlyCommand** (
