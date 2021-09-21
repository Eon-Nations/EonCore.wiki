# Commands

Part of the server experience in Minecraft is commands. It is where players can interact directly with the server and benefit from the external code. Most of the commands in this plugin are quality of life, while others are for moderation and keeping the server in a healthy state. The implementation of each commands varies widely. Some command classes are huge and some are small, depending on how hard the task was. Here's the full list of commands and a brief description of what each one does so reading through the repository is easier.


## Commands List
* **AdminGUICommand** (Opens the "main menu" GUI for admins)
* **BackCommand** (Enables teleportation back to the previous death. Only works once. Calls a Bukkit event, which the DeathBackListener listens for and executes the logic)
* **ClearChatCommand** (Enables admins to clear the chat to keep it clean and safe)
* **ClearInventoryCommand** (Admins can clear either their own inventory or someone else's for convenience)
* **CommandSpyCommand** (Sends all command usage from the server to admins if toggled)
* **CreativeCommand** (Simple command to switch to creative mode)
* **DirectMessageCommand** (Command to send a private message to another player. Can be used by everyone)
* **DiscordCommand** (Sends the player a message with the current Discord invite)
* **DisposalCommand** (Opens a GUI for anyone to dump items into to be trashed for convenience)
* **EnderChestCommand** (Opens a virtual ender chest wherever a player is)
* **ExtinguishCommand** (Enables Admins to extinguish players who are burning in game)
* **FeedCommand** (Fills the player's food bar and gives saturation to imitate food behavior)
* **FixCommand** (Players can fix items in their hand or all of the items in their inventory, if permission is given)
* **FlyCommand** (Players can toggle fly with this command, regardless of gamemode, given the right permission)
* **FreezeCommand** (Allows admins to freeze players on command. This command is used for moderation of players)
* **GamemodeCheckCommand** (Used by admins to check a player's gamemode)
* **GetPositionCommand** (Gets the current position of the player and sends it to them)
* **GrindstoneCommand** (Opens a virtual grindstone for player's to use in game. This can be obtained as player's rankup)
* **HatCommand** (Puts the player's item in hand into the helmet slot, so it puts the item as the hat on the player)
* **HealCommand** (Sets both the food and health bar to 20. Used by moderation)
* **HelpCommand** (Displays a GUI that gives general information about the server and helps the player get familiar with the server)
* **InvseeCommand** (Allows moderation to see into a player's inventory and modify it as necessary)
* **KickCommand** (Allows moderation to kick player's if they are inhibiting the experience of everyone else)
* **MutedCommand** (Moderation can see everyone who is muted and why. And if they need to, unmute them)
* **NightVisionCommand** (Gives infinite night vision on the executer or anyone else. Used for moderation)
* **PickupCommand** (Enables/disables pickup for a player. Used by moderation)
* **PlaytimeCommand** (Sends the amount of playtime a player has on the server) **Not Finished Yet**
