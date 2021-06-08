The room class is a coded representation of a category in Discord. However, it adds a lot of extra and useful functionality used by other commands and classes like the Activity class.  

A room has a `category` and can have many voice and text channels in it. Some of those channels can be safe channels, that is, channels that a user can NOT delete from the discord UI. These channels are usually connected to other functionality, for example, with the Cave class, the incoming ticket channel would be a safe channel. We want to make sure that channel is not removed!  

A room can also have limited visibility to specific users or roles.  

A room can also be locked behind a 'agree to rules' page. Where users must read some rules and react to such rules to gain access to the entire room.

The Room class has functions to:
* add and remove channels
* hide, lock, delete and archive the room
* give room access to certain roles or users
* remove room access to certain roles or users

## Usage
To use a room, one must create a `Room` object and call the `init()` function.
**If you do not run the `init()` function, the program will not work!**