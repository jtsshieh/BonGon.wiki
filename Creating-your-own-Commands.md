# **Creating your own Commands**
## It is really simple to create your own Commands with BonGon. You will need to know how to program in node.js and have your environment all set up. Set up as in Node.js set up and the source retrieved. If you are looking for a good free code editor, definitely try out Atom or Visual Studio Code. Anyways, the list of things to do is down below.
***

_1. Create the file_

_2. Set up the Config_

_3. Set up the help_

_4. Set up the area for code_

***

### Create the file

Go into the commands folder. Then create a new file and name it `Name.js` where Name is equal to the name of the command you want to make. After that, you are ready for the next step.

***

### Set up the Config

Now go into that file. After that, go into the file's content. Then, paste this in.
```js
exports.conf = {
    aliases: [],
    guildOnly: true
};
```
Alias is an array of strings for the aliases. You cannot use an alias more than one or bad things will happen. guildOnly is a boolean of whether you want the command to run in a guild only or in guilds and DM channels. Once you configure them, that's it for the config part.

***

### Set up the help

Below the config, paste in this
```js
exports.help = {
    name: 'name',
    description: 'A wonderful description',
    usage: 'Params',
    permlevel: 0,
    category: 'NONE'
};
```

First, replace `name` with the name of the command. Must match the name of the file without the js or the bot will error. This is just another check. The description is a wonderful description of your command. Usage is how a command will be run. Parentheses mark that the param is optional and `<>` mark the param as required. Inside those, use this layout `type:name` where type is a like text or number and name is the name of the param like search term. you will need to include the command in front but the prefix cannot be put as it'll be different for every guild. The category is what category the command should be placed in. This will appear in the help embed. Once you finish filling that out, your command is now ready for the last step.

***

### Set up the area for code

Setting up the area to code is not too hard. First, paste this at the top of your file.
```js
exports.run = async (bot, msg, args, prefix) => {

};
```
 
The variables passed in are in a table below.

| Variable|         Meaning        |
|:-------:|:----------------------:|
|   bot   |   The client variable  |
|   msg   |  The message variable  |
|  args   | The arguments in a list|
|  prefix |   The guild's prefix   |

Inside the brackets is where your code goes. After creating your command, BonGon will use your config and help settings when you run the bot and the help.
 
***

I hope your bot was able to run and if it didn't, feel free to DM me a message on Discord. My tag is **jtsshieh#6424**
This pretty much wraps up this tutorial! Hope you enjoyed it


***

If you found any errors in this, please make a PR fixing it as I would really appreciate it