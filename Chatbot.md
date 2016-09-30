# Setup
To make setting up the bot simpler we're going to use Microsoft's [Bot Framework](https://docs.botframework.com/en-us/node/builder/overview/) for [Node.js](https://nodejs.org).

## Installing Node
Go to Node's [website](https://nodejs.org) and download the latest version of node (6.7.0). Open the terminal/command prompt and type in 
```
node -v
```
You should see something like: 

![Node in console](https://www.dropbox.com/s/mqvtg653auop5km/node_screen.png?dl=1)

### Installing packages

We also need some packages (code from other people). To get those, write 
```
npm install request
```

and 
```
npm install botbuilder
```

in the command line and wait for the installations to finish.

## Configuring sublime
We recommend using [Sublime](https://www.sublimetext.com/3) as your editor. When you have downloaded and installed it, you can set it up in such a way that it can run your code. Goto __Tools -> Build System -> New Build System...__ and write
```
{
	"shell_cmd": "node ${file}"
}
```
Now you can run your code inside your editor!