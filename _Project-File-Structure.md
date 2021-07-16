### /nwplus_discord_bot

You must have the following dot files:
.env
.eslintrc.js
.gitignore

### Main JS File
app.js is the start of our bot, it creates the Discord Client and makes the login.
It also listens to client events like new messages and new guild.

### JSDoc Files
jsdoc-conf.json and jdoc-styles.css are the config files and style files accordingly for our JSDocs website.
IF you have to move these files, you need to edit some hard-coded paths in the files.

### discord-services.js
A file with utility functions used for commands and classes. TODO move them to a Utility folder!

### package and md files
The package files are npm files with scripts and package requirements.
The other md files hold our project info, license, and security information.

## /classes
Contains all the OOD classes used for this bot.
Anything that is not a command usually goes in here.

## /commands
Contains all the command group folders that then contain command files.
ONLY command groups and command files should be in this folder.

## /db
Contains all the db controllers.

## /docs
Contains the documentation pages for GitHub Pages

## /logs
Contains folders for each server and the log files within.

