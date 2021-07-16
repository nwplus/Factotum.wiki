Activities are a special and more advanced kind of bot functionality, thus its own section in this wiki and the codebase.

Users can create straightforward activities with the Activity class, however, the other more specific activities have more advance and unique features. Having said that, all specific activities like Cave and Coffee Chats extend the Activity class and thus contain the basic building blocks and features.

Because all the activities extend the Activity class, certain functions need to be overwritten and certain design decisions must be followed!

## What is an activity?
An activity and thus the Activity class is made up of:
* A room -> where the activity happens, it is usually locked to a role, but if given the @everyone role, then anyone can see it
* an admin console -> a Console that lives in the admin channel where admins can call activity features from
* name -> name of the activity, usually the room's name too (category name)

You would think the activity has a features list, but we don't have one since the features are called from the Console object!

What the Activity class does is hold the feature's code, and add the features to the Console.
It also connects the feature's code to the activity's room (and thus its channels) and the Console.

In conclusion, an Activity is a combination of a Room locked to certain roles, feature functions, and a Console with such features!

## What are activities for?
Activities are a fast way of creating a room with special permissions and allows the admins to control the room's channels via the admin console.

### Main Activity Features
The main features given by the activity class are:
* add/remove channel -> linked to the room
* delete/archive
* shuffle users throughout voice channels, and recall them back to one channel
* distribute stamps
* lock the activity behind a rules page

These features are hardcoded in the Activity class. Remember, Activity features are just code functions in the class that are then connected to the Console for users to be able to use!

## Using an Activity
To use an activity, you need to create the object and call its `init()` function! Calling `init()` creates the activity's room (channels), this can not happen in the constructor since its an async job.

The Activty class has a static function that can help with prompting the admin for the roles allowed to enter the activity. You can set the call to automatically add staff to the list.
```
let allowedRoles = await Activity.promptForRoleParticipants(message.channel, message.author.id, true);
let activity = new Activity({ activityName, guild: message.guild, roleParticipants: allowedRoles, botGuild});
await activity.init();
```
For a full example look at the new-activity command.

## Extending the Activity Class
When creating a new activity type, you need to extend the Activity class to get the basic functionality and the Room and admin Console.

`class NewActivity extends Activity {}`

You also need to call the super constructor and provide the activity name, guild, the participating roles, and the botGuild.

`super({activityName, guild, roleParticipants, botGuild});`

You can also use the Activity.ActivityInfo typedef that holds all the Activity params needed to start it.

`constructor(activityInfo) {
        super(activityInfo);
}`

You then need to override two key functions, if you don't override them, the activity won't work properly.
### 1. Override the `init()` function
You must call `super.init()` first, then create any channels in the room, or any other initialization procedures you need to do that you couldn't in the constructor.
```
async init(channel, userId) {
        await super.init();
        // add another channel
        await this.room.addRoomChannel({
            name: '☕' + 'join-activity', 
            info: {
                type: 'text',
                topic: 'This channel is only intended to add your team to the activity list! Please do not use it for anything else!',
            }, 
            isSafe: true
        });
        return this;
}
```
The function must be async, and it must return `this`.

The Activity `init()` function creates the room, adds the features to the console, sends the console to the admin channel, and returns itself.

### 2. Override the `addDefaultFeatures()` function
This is where you add your features, remember your features are just class functions that will be used by the console when a user activates the console feature via emoji reaction.

The fastest way to add the features, is to create a list of Console.Feature objects and then loop over the list to add them to the admin console:
```
/** @type {Console.Feature[]} */
        let localFeatures = [
            {
                name: 'Team Shuffle',
                description: 'Shuffle all the teams from the main voice channel to the other channels.',
                emojiName: '👨‍👩‍👧‍👦',
                callback: (user, reaction, stopInteracting, console) => {
                    this.groupShuffle();
                    sendMsgToChannel(console.channel, user.id, 'The teams have been shuffled!');
                    stopInteracting();
                },
            },
            {
                name: 'Reset Teams',
                description: 'Remove all the signed up teams.',
                emojiName: '🗜️',
                callback: (user, reaction, stopInteracting, console) => {
                    this.resetTeams();
                    sendMsgToChannel(console.channel, user.id, 'The teams have been deleted so new teams can join!');
                    stopInteracting();
                },
            },
            {
                name: 'Add Team Slot',
                description: 'Adds a team slot and a voice channel for them.',
                emojiName: '☝️',
                callback: (user, reaction, stopInteracting, console) => {
                    this.addTeamSlot();
                    sendMsgToChannel(console.channel, user.id, 'A new team slot has been added!');
                    stopInteracting();
                },
            }
        ];

        localFeatures.forEach(feature => this.adminConsole.addFeature(feature));

        super.addDefaultFeatures();
```
You then have to call `super.addDefaultFeatures()` to add the Activity class features.

For full examples look at any of the Custom Activities below!

## Cave Class
The [Cave Class](https://nwplus.github.io/Factotum/Cave.html) is a custom Activity used to create a Ticket Manager instance in Discord. It is an advanced custom activity!

The Cave Activity's Room is the private room for user's with the helper role (users that will answer tickets).
The activity then creates a second public room where other users can ask questions and send tickets from.
The activity also creates the TicketManager instance and has the ability to create subRoles specific to the ticket system. These subRoles are used for helpers to specify their sub topic of choice, and then users can ask questions in that sub topic.

Because the cave's features emojis are not hard coded but are chosen by the admin when creating the activity, this Activity uses a Featur's static function `Feature.create()` to create a good Feature no matter what kind of emoji is given. To learn more about the emoji issue head over [here](#).

```
addDefaultFeatures() {
        /** @type {Console.Feature[]} */
        let localFeatures = [
            Feature.create({
                name: 'Add Sub-Role',
                description: 'Add a new sub-role cave members can select and users can use to ask specific tickets.',
                emoji: this.caveOptions.emojis.addRoleEmoji,
                callback: (user, reaction, stopInteracting, console) => this.addSubRoleCallback(console.channel, user.id).then(() => stopInteracting()),
            }),
            Feature.create({
                name: 'Delete Ticket Channels',
                description: 'Get the ticket manager to delete ticket rooms to clear up the server.',
                emoji: this.caveOptions.emojis.deleteChannelsEmoji,
                callback: (user, reaction, stopInteracting, console) => this.deleteTicketChannelsCallback(console.channel, user.id).then(() => stopInteracting()),
            }),
            Feature.create({
                name: 'Include/Exclude Tickets',
                description: 'Include or exclude tickets from the automatic garbage collector.',
                emoji: this.caveOptions.emojis.excludeFromAutoDeleteEmoji,
                callback: (user, reaction, stopInteracting, console) => this.includeExcludeCallback(console.channel, user.id).then(() => stopInteracting()),
            }),
        ];

        localFeatures.forEach(feature => this.adminConsole.addFeature(feature));

        super.addDefaultFeatures();
    }
```


## Coffee Chats Class
The [Coffee Chats Class](https://nwplus.github.io/Factotum/CoffeeChats.html) is a special activity that adds some cool voice channel team shuffling. It was intended to be used for teams to be shuffled with mentors to receive help prior to them working on their idea.

A very simple example of a custom Activity class, good to look over to understand the code!

## Workshop Class
The [Workshop Class](https://nwplus.github.io/Factotum/Workshop.html) is the most advanced custom Activity! It integrates features, more consoles, more rooms, and a ticket system.

It is used to facilitate workshops with TA support over discord.