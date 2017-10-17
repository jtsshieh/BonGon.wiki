# **Self-hosting on Heroku**
## Self-hosting on Heroku is highly supported with BonGon. Everything has been configured except for a few things that you would need to configure.Those items are in the list below.

***

_1. Discord bot token_

_2. Google API key_

_3. Retrieving the source_

_4. Getting into Heroku and configuring it_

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

The next part of hosting is to actually **GET** the code for the project. To do this, you will have to Fork it off of my repository. Go to the repository and hit Fork. It'll take a few seconds but then you'll have your copy of the code. That's all you really need to do to get the source!!

***

### Getting into Heroku and configuring it

This is probably the hardest part of self-hosting. But, I have made your life easier if you are using Heroku as I already configured part of the project. You just have to input your own things.Go to [Heroku's Website](heroku.com) and make an account. Then, create a project and name it whatever you want. 

First, we can input all the things. Go to the settings tab and find config vars

![](https://image.prntscr.com/image/0IXTD5jnRVmMccgxzOVClg.png)

Then, click reveal and then input the following things. For the first box, type **TOKEN** with all caps. Then input your Discord app's token into the box next to it. Under that, type **GOOGLE** in all caps and next to that, input your Google API Key. Now, you have successfully given Heroku your tokens.

Next up is to configure FFMPEG.We can do that using buildpacks. Scroll all the way down until you see build packs. Then in the next free space available, paste this in `https://github.com/jonathanong/heroku-buildpack-ffmpeg-latest`


That's all to it for the settings page

The next step is to give Heroku the code. To do that, go to the Deploy tab. Then under Deployment method, click on Github. Heroku will ask you to authenticate with GitHub. Once that is all done, add the repository name. The default is **BonGon** but if you changed it then input that. Then push the enter key and you should be good. Last, click `enable automatic deploys` and the bot should be running!!

Now one last thing to do is to disable the web dyno. Go to the overview tab and click configure dynos.

![](https://image.prntscr.com/image/Po13xmlVSpO0CjNC3DCM1w.png)

Then Click the pencil icon right next to the web one and turn it off. That's it!!

***

I hope your bot was able to run and if it didn't, feel free to DM me a message on Discord. My tag is **jtsshieh#6424**
This pretty much wraps up this tutorial! Hope you enjoyed it


***

If you found any errors in this, please make a PR fixing it as I would really appreciate it