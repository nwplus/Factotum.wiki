When developing Factotum we want to try and use OOD principles and thus Objects and classes. Below you can find a list of all the objects in use and their connection to the bot's functionality as a whole!

Classes are divided into three categories:
1. Bot -> any classes that hold state data or logic for the bot
2. UI -> any classes used to represent data in Discord UI
3. classes -> any other misc classes that don't fit the previous two categories

The Wiki follows the folder structure!

# Bot Category
## BotGuild Object
Because the bot needs to hold data for each guild(server) it is in, we created the [BotGuild Class](#) to hold all that data. This object is also a MongoDB object for persistence.

This object is used a lot to get the bot settings for the specific server, it is passed to all commands that extend the PermissionCommand.
This object is also easily recovered from MongoDB if you have the guild ID.

## Features
### Ticket System
The ticket system has the [TicketManager Class](#) and the [Ticket Class](#). Ticket objects can only live inside TicketManager objects.

### Verification
The [Verification Class](#) is currently a utility class that only holds verification logic. This is planned to change!

### Stamps
The [StampManager Class](#) is currently a utility class that only holds stamp logic. This is planned to change!

### Team Formation
The [TeamFormation Class](#) holds Team Formation feature logic and data.

### Team Roulette
The [Team Class](#) holds Team information and logic used for the TeamRoulette command.

## Activities
### [Activity Class](#)
### [Cave Class](#)
### [Coffee Chats Class](#)
### [Workshop Class](#)

***

# UI
## Console
### Console
### Feature
## Room
### Room
The [Room Class](#)