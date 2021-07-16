When developing Factotum we want to try and use OOD principles and thus Objects and classes. Below you can find a list of all the objects in use and their connection to the bot's functionality as a whole!

Classes are divided into three categories:
1. Bot -> any classes that hold state data or logic for the bot
2. UI -> any classes used to represent data in Discord UI
3. classes -> any other misc classes that don't fit the previous two categories

The Wiki follows the folder structure!

We also use a Prompt Package developed by Maggie and JP that was previously part of this codebase but was extracted to be used by other developers.

You can find more information on all of our classes in our [website](https://nwplus.github.io/Factotum/index.html).

# Bot Category
## BotGuild Object
Because the bot needs to hold data for each guild(server) it is in, we created the [BotGuild Class](https://nwplus.github.io/Factotum/BotGuild.html) to hold all that data. This object is also a MongoDB object for persistence.

This object is used a lot to get the bot settings for the specific server, it is passed to all commands that extend the PermissionCommand.
This object is also easily recovered from MongoDB if you have the guild ID.

## Features
### Ticket System
The ticket system has the [TicketManager Class](https://nwplus.github.io/Factotum/TicketManager.html) and the [Ticket Class](https://nwplus.github.io/Factotum/Ticket.html). Ticket objects can only live inside TicketManager objects.

### Verification
The [Verification Class](https://nwplus.github.io/Factotum/Verification.html) is currently a utility class that only holds verification logic. This is planned to change!

### Stamps
The [StampManager Class](https://nwplus.github.io/Factotum/StampsManager.html) is currently a utility class that only holds stamp logic. This is planned to change!

### Team Formation
The [TeamFormation Class](https://nwplus.github.io/Factotum/TeamFormation.html) holds Team Formation feature logic and data.

### Team Roulette
The [Team Class](https://nwplus.github.io/Factotum/Team.html) holds Team information and logic used for the TeamRoulette command.

## [Activities](https://github.com/nwplus/Factotum/wiki/_Activities)
Activities are a special and more advanced kind of bot functionality, thus its own section in this wiki and the codebase.

Users can create straightforward activities with the Activity class, however, the other more specific activities have more advance and unique features.
Having said that, all specific activities like Cave and Coffee Chats extend the Activity class and thus contain the basic building blocks and features.

Because all the activities extend the Activity class, certain functions need to be overwritten and certain design decisions must be followed!

More information about activities can be found on their own wiki page!
***
# UI
## [Console](https://github.com/nwplus/Factotum/wiki/_The-Console-and-Feature-Classes)
Consoles are the most common way of interacting with users, especially when the user can respond at any time and there are multiple options for the user to choose from.

The console represents a Discord Message, with a Discord Embed and a ReactionCollector, users interact with the console by reacting to the message.

## [Room](https://github.com/nwplus/Factotum/wiki/_The-Room-Class)
Room object represents a Discord Category. However, it has more advanced features than a regular Discord Category. For example, a Room can have safe channels the bot is not allowed to remove, it can also add and remove view permissions to different users and groups. 

The Room class is used throughout our codebase, most notably, with our activities.
## Advanced Discord Prompts
We also use a package that was originally part of this codebase but was then extracted to be used by other developers, you can learn more about this package and its features [here](https://www.npmjs.com/package/advanced-discord.js-prompts).

This package is the second-best way of communicating with users. It allows you to prompt users for different things like text, numbers, roles, users, etc. It is very customizable but simple and elegant.

# Miscellaneous Classes
## The Permission Command
A useful command to lock command behind permissions or channels. Learn more [here](https://github.com/nwplus/Factotum/wiki/_The-Permission-Command)