# Placement
Commands are loaded automatically from the `commands` directory by the commands module. Non-JS files are ignored, and sub-folders are not traversed as they are reserved for loading sub-commands. 

# Structure
Two versions of command file are currently supported and the version is detected automatically when loaded. New commands should use the **Class** structure but some old commands currently still use the **Object** structure. Both use the same variable and function names, but Object commands pass the `bot` object as a parameter to each function, instead of as a variable.

## Object Commands
Object commands are the original command structure and is therefore deprecated, old commands still use this structure so it is detailed below:
```js
module.exports = {
    name: "Example Command",
    usage: "example :param :param",
    usageExample: "example Hello World",
    detailedHelp: "This is an example of an Object command",
    categories: ["misc"],
    requiredPermissions: ["EMBED_LINKS"],
    commands: ["example"],
    guildOnly: true,
    run: async function (context, bot) {

    }
};
```

## Class Commands
Class commands are the new version, which uses a Class instead of an object. The `bot` instance is accessible as a variable instead of being passed in to each function.
```js
module.exports = class ExampleCommand extends Command {
    name = "Example Command"
    usage = "example :param :param"
    usageExample = "example Hello World"
    detailedHelp = "This is an example of a Class command"
    categories = ["misc"]
    commands = ["example"]
    guildOnly = true
    async run(context) {

    }
};
```

# Properties
Commands can have variables that determine how/where they can be used. These are detailed below.
| Name | Type | Note | Desc |
|------|------|------|------|
|name|String|Required|Command Name.|
|usage|String|Required|The syntax of the command.|
|commands|Array[String]|Required|Aliases of the command, first item is considered the "main" command.|
|rateLimit|Number|Optional|Ratelimit weight.|
|requiredPermissions|Array[String]|Optional|An Array of [Permissions](https://discord.js.org/#/docs/main/stable/class/Permissions?scrollTo=s-FLAGS).|
|categories|Array[String]|Required|Help categories the command is in.|
|detailedHelp|String|Optional|Used for !help and on the command pages.|
|usageExample|String|Optional|An example of using the command, used by !help and by command pages.|
|responseExample|String|Optional|An example response for the command in usageExample, used by !help and command pages.|
|hidden|Boolean|Optional|Hides the command from help commands.|
|premium|Boolean|Optional|Restricts the command to Premium subscribers.|
|unwholesome|Boolean|Optional|Disables the commands in servers with Wholesome Mode enabled|
|vote|Boolean|Optional+Deprecated|Restricts the command to people who have voted in the last 12 hours.|
|adminOnly|Boolean|Optional|Only allows the command to be run when admin = 1|
|guildOnly|Boolean|Optional|Only allows the command to run in a Guild|
|settingsOnly|Boolean|Optional|Only allows the command to be run by users with the role defined by settings.role or the Administrator permission|
|noSynthetic|Boolean|Optional|Disables the command in Synthetic Contexts (e.g. Custom Commands, Buttons)|
|slashHidden|Boolean|Optional|Disables creating a Slash Command for this command|
|points|Number|Optional|The number of Points required to use this command.|
|slashCategory|String|Optional|The sub-command used for grouping similar commands together through slash-commands.|
|argDescriptions|Object|Optional|Used for finer control over slash command objects. This needs it's own page.|
|contextMenu|Object|Optional|Used to create context menu interactions. This also needs it's own page.|
|nestedDir|String|Optional|Specifies a directory to load sub-commands from. See [the sub-commands section.](#sub-commands).|

# Functions
Functions can also be used to add or override behaviour. For object commands, these each have `bot` as the last parameter.
| Name | Type | Note | Desc |
|------|------|------|------|
|init|function()|Optional|Ran when the command is loaded|
|handleError|function(context)|Optional|When when the command parser receives invalid input. Overrides the Default error handler.|
|middleware|function(context)|Optional|Runs immediately before the command and any sub commands. Expects a boolean return value, false will halt execution.|
|run|function(context)|Optional|Ran when the command is executed or for sub-commands runs when the sub-command is not entered or is invalid. If run is not specified the nested command help function is ran.|

# Sub-commands
Sub-commands are commands which exist under another command, for example !settings set. These commands are loaded from a sub-directory of commands specified by the `nestedDir` property, and have an identical structure to top-level commands.