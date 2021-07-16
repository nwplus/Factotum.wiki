The Feature class is used only inside the Console class. Thus the grouping in this wiki.

You can think of the Console as the location where all the logic for user interaction happens, and Features just being a data type with the feature's information like name, description, action, etc.

It was decided to create a Feature class instead of using a typedef to have more control and be able to add logic if needed.

## Console Class
The console class represents a Discord UI Message that contains an embed with information and possible actions through the use of emojis and an emoji collector.

This is the most common way the bot will interact with users.

Because a Console is just a Discord UI object, it must be contained in a Discord Message. Therefore, the class holds the Discord UI message it lives in as an object property.

**A Console object can exist within the bot without it actually existing in Discord if the sendConsole() function is not called.**
Due to this, the Console class must know when constructed to what channel it should be sent. It can only be sent to a text or DM channel for obvious reasons.

### Console Embed
Because a console resembles an embed, please read more about embeds [here](https://discordjs.guide/popular-topics/embeds.html#using-the-embed-constructor).

The following embed properties are directly connected to the console embed:
* title
* description
* fields
* color

Only the color and the fields in the embed can be changed without having to re-send the console.

### Console Features and Emoji Collector

The different actions users can take within a console are called console features. A Feature class is explained further down!

Users interact with a console feature by reacting to the console (a Discord message) with the Feature's emoji. As such the console holds a ReactionCollector and its options as class properties.

Each console feature has its own embed field where it explains the Feature's actions. This data is given by the Feature object!

By design, a user can only interact with one console feature at a time. The console keeps track of users interacting with it via the interacting property.

### What can a Console do?
* Can add and remove features without re-sending the console, the original message is edited
* Can add regular fields to the console embed
* Can change the console embed color
* Can delete itself and stop the collector

## Feature Class
The Feature class represents an action or interaction a user can do with a Console object.

A Feature has:
* A name and description to explain what the feature is and what the user would have to do
* An emoji name that links back to a server emoji or a discord emoji, this emoji is present to the user and it is used by the console reaction collector to know what feature the user want to start interacting with
* A callback which is called by the console when a user wants to interact with this feature
* A remove callback which is called by the console when a user that previously reacted with the feature emoji, removed the reaction

The Feature class is used to hold important data as an object rather than a type definition. This makes it easier to handle and to add further logic in the future.

This has also let us standardize what Feature data is used to create the embed field for this feature.

