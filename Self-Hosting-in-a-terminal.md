# **Self-hosting in a terminal**
## Self-hosting on your own computer is simple with BonGon. If you are on windows, you would have a nice .bat file that I created to run the bot called `startbot.bat`. Other than that, the fundementals are layed out below in a list. Those are all the things you'd need to do to self host on your own machine.

***

_1. Discord bot token_

_2. Google API key_

_3. Retrieving the source_

_3. Download Node.js_

_4. Download all packages_

_5. Configure the tokens_

_6. Run the bot_ 

***

### Getting a Discord bot token

Getting your Discord bot token is as easy as going to [here](https://discordapp.com/developers/applications/me), signing in if needed and creating an app.

![](https://image.prntscr.com/image/AsPXuqJyS__8HVbXFNnWHw.png)

Then, click Create a bot user. In the area below, you should find _click to reveal_ next to the word _token_. Click that and note that huge string of characters for later.

![](https://image.prntscr.com/image/C0Hkyw3JT7ufY6xultse3g.png)

***

### Getting a Google API Key

Getting a Google API key requires you to have a google account. If you don't have one, sign up for one. This key will make searching youtube work. Without this, the bot will error.

When you have your google account, go to [https://console.developers.google.com/](this page) That will bring you to the Google API Console. From there, create a project and enable the **YouTube Data API v3**.

![](https://image.prntscr.com/image/LUUsF91MTc2YjqQ9Xs5xzA.png)

Next, create a new set of credentials and note the key. That will be your Google API Key.

![](https://image.prntscr.com/image/0SuDb2HTQXqjpJPK_7KfAQ.png)

***

### Retrieving the source

The next part of hosting is to actually **GET** the code for the project. To do this, you will have to Fork it off of my repository. Go to the repository and hit Fork. It'll take a few seconds but then you'll have your copy of the code. That's all you really need to do to get the source!! You also need to clone the source. On your fork, click the clone button and then Download as ZIP. Then save it to somewhere you know and trust. Other than that, you have BonGon's latest code.

***

### Download Node.js

To download node, first, go to [this link](https://nodejs.org/en/download/current/) to download it. Next, Pick your operating system and run the installer (next, next, next, you name it). After that, node.js should be installed on your system.

***

### Download all packages

Go into your console or terminal and run the command `npm init`. Follow all the instructions and then run the command `npm install`. After you finish running those command, you have installed all the packages.

Terminal means Command Prompt, Mac Terminal or the Linux Terminal.

***

### Configure the tokens

To configure the tokens, first, go into the bot.js file. In there, run find and replace. Then in the find box, type `process.env.TOKEN` and in the replace box, type your Discord Bot Token. Then go into the commands folder and into `play.js`. In there, run a find and replace again and replace `process.env.GOOGLE` with your Google API key. After that, your tokens are all put in and you are ready to move on to the next step.

***

### Run the bot

To run the bot, it is as simple as opening your terminal and typing `node bot.js --production`. But, you need to make sure you are in the folder where the bot.js file is located in.

Terminal means Command Prompt, Mac Terminal or the Linux Terminal

***

I hope your bot was able to run and if it didn't, feel free to DM me a message on Discord. My tag is **jtsshieh#6424**
This pretty much wraps up this tutorial! Hope you enjoyed it


***

If you found any errors in this, please make a PR fixing it as I would really appreciate it