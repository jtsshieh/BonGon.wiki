# **Creating your own Handlers for events**
## Since BonGon is really modular, events are stored in a single file. That also means that it'll be much easier to add your own handlers for events. Below is a list of what this wiki article will cover.
***

_1. Create the file_

_2. Set up the layout_

***

### Create the file

Go to the events folder. Then create a new file and name it `Name.js` where Name is equal to the name of the event you want to make. Events are listed under Client in the Eris Docs.

***

### Set up the layout

Setting up the area to code is not too hard. First, paste this at the top of your file.
```js
exports.run = async (bot) => {

};
```
You will also have to pass in the required variables next to bot for the specific event. Variables are listed under the Event in the Eris Docs.

Inside the brackets is where your code goes. After creating your event, BonGon will compile it at runtime. 
 
***

I hope your bot was able to run and if it didn't, feel free to DM me a message on Discord. My tag is **jtsshieh#6424**
This pretty much wraps up this tutorial! Hope you enjoyed it


***

If you found any errors in this, please make a PR fixing it as I would really appreciate it