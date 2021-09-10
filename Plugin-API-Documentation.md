# Floatzel Plugin API docs
This page will give you the basic knowledge required to write plugins.<br>
Before you begin, please stop and get a basic grasp of how javascript works. All floatzel plugins are written in javascript, so you need to know how to use it.
# Example plugin
```js
var ownerCmd = false;
var adminCmd = false;
var name = "myplugin";
var help = "my amazing plugin!";

function run() {
	with (imports){
		sendMessage("Fuck you, im testing this shit");
	}
};
```
The above code is a fully working plugin that will execute in the bot if ran. You should be able to take this and expand upon is greatly.
# Installing and Running plugins
Installing Floatzel plugins is very easy. Simple make your plugin, save it as a .js file and put it in the "plugins" folder in the same folder as Floatzel's jar is. To run the command, simply use the "papi run" command within discord, giving the argument of the filename of the plugin. So if you installed a plugin with a name of "test.js", you would execute it with "papi run test"
# Plugin Requirements
The following segments will go into more details about what is required out of each plugin before it can run correctly
## var ownerCmd (true/false)
Setting this to true will make the plugin require the user to be a bot owner before he can execute the plugin.
## var adminCmd (true/false)
Setting this to true will require the user to be a bot admin before the plugin can be executed.
## var name (String)
The string you set here will be used if someone tried to register the plugin as a command. Make sure it doesn't conflict with any of the other command names already in use within the bot!
## var help (String)
This is used as the command's help text when registered as a command. not very interesting but still nice to have
## Main function
```js
function run() {
	with (imports){
		...
	}
};
```
The plugin executor, once it has passed all permission checks, will try to execute this function. it accepts no arguments and is passed none to begin with. The "with (imports)" statement is required to be able to access any other java classes in the bot.
# plugin API: Provided objects
upon running a plugin via the standard API, every plugin gets the same set of 4 objects it can use at runtime for various things.
## event
the CommandEvent of the command that was run. This is the interface for most of the low level JDA stuff, but directly using it is rather hard if you don't know how JDA works.
## guild
a Guild object of the guild the command was run in.
## channel
a TextChannel object, can be used to send messages to.
## message
a Message object, it points to the message containing the command text. It allows you to get any message attachments from said message
# Plugin API extensions docs
the plugin api includes many functions for ease of programming them without having JDA get in the way of everything.
## sendMessage(String)
This is a much easier way to send messages instead of doing it the weird JDA way. Also handles queueing for you!
## getArray(Message)
This is used to get a uint8array of bytes of the message's attachment.
## sendFile(Uint8array, String, CommandEvent)
this is used to send a file to the discord channel the command was run in. the String argument is required for a filename for the uploaded file.
## getId()
Returns the id of the author who sent the message as a string
## hasAccount(String)
checks if the user id in the provided string has a account or not, and if they don't, makes them one. Returns a boolean
## loadAccount(String)
returns an integer containing the current  amount of money a user has stored away
## saveAccount(String, Integer)
saved a new balance provided as an integer to the id  of the user provided as a string to the database
# External Packages
The plugin API has very bare bones support for nodejs packages. They will most likely work if they dont rely on node too much. Simply place the folders for your plugins into the "node" folder in the plugins folder and you should be able to just use require('name') to load them