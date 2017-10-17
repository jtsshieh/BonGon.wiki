# **Creating your own Functions**
## Functions in BonGon are code that will be used a lot. Since BonGon uses them a lot, I decided to let you also create your own really easily. You just need to know how to program in Node.js and have your environment all set up. Down Below is a list of what I will be covering.
***

_1. Create the file_

_2. Set the base layout_

_3. Set up the function layout_

***

### Create the file

Go into the functions folder. Then create a new file and name it `Name.js` where Name is equal to the name of the function you want to make. After that, you are ready for the next step.

***

### Set up the base layout

In this step, the goal is to write a statement that will export the function. First, paste the code below and then I will tell you what it does.

```js
module.exports = (bot) =>{

}
```

The code above exports the code inside of it and passes in the bot parameter. The `bot` parameter is the Eris Client.

That is the base layout for the function! Now, time to set up the function layout
***

### Set up the function layout

To set up the function layout is actually your choice. The way you want to set it up is up to you but remember that as soon as you put the base layout, any code inside is required and loaded into the memory.

I would personally do this but you could do whatever you want. 

```js
bot.FUNCNAME = () => {
    //Code goes here
}
```

If you want to use that, feel free but inside the parentheses are the parameters and FUCNAME is the name of the function. Make sure to paste this inside the `module.exports`. To call this function, you'd simply write this line. 
```js
bot.FUNCNAME();
```
That'll run the function. The other choices are if you prefer another way but I think this is the simplest.

***


I hope your bot was able to run and if it didn't, feel free to DM me a message on Discord. My tag is **jtsshieh#6424**
This pretty much wraps up this tutorial! Hope you enjoyed it


***

If you found any errors in this, please make a PR fixing it as I would really appreciate it