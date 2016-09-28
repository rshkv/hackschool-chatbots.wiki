# JavaScript Basics
Welcome to our Hackschool! This wiki entry is meant to accompany our introduction to JavaScript. We will discuss the code examples given here. If you get stuck or need a reminder, look here.

## References
This is an overview of references you should check out whenever you need help.
* It would be shameless to not name [Google](www.google.com). Most questions you have someone else had before. <br> Queries like _js split sentence in words_ do the job (note the _js_).
* Chances are high Google will point you to [StackOverflow](www.stackoverflow.com), a big, popular, live-saving Q&A website 
for coders. Don't user their search, Google does that better.
* If Google, doesn't point you to StackOverflow, it might point you to the [official JavaScript documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference).
* Also check out this short but sufficient [Cheat Sheet](http://marijnhaverbeke.nl/js-cheatsheet.html).
## Hello, Console
Normally, you write JavaScript in a text file and then load that file in your browser or _Node.js_. We will, too. But for a quick start, you can run JavaScript directly in your browser. Open any [website](https://en.wikipedia.org/wiki/JavaScript). In Chrome, go to __View → JavaScript Console__. In Safari, go to __Preferences → Advanced__ and make sure "_Show develop menu in menu bar_" is activated. Then go to __Develop → Show Error Console__. You'll see something like this:

![JS Console](https://www.dropbox.com/s/y09hmd73de5bccy/console.png?dl=1).


## Variables and values
Variable store all kinds of values. 
```js
var participants = 5; // Declares a variable named 'winners' and assigns the number '2' to it
var name = "Hackschool"; // Here we assign a string of characters 'H-a-c-...' to the variable

var isFun; // This only declares a variable
isFun = true; // And this assigns a truth value to the variable
```
We _declare_ a variable with `var`. We give it a name and then _assign_ (using `=`) any of the JavaScript datatypes (numbers, strings, truth values, arrays, and objects).

## Arrays
Arrays are sequences of values.
```js
var someNumbers = [0, 1, 2, 3, 4, 5];
```
We use hard brackets (`[ ]`) to indicate an array. Inside those brackets goes any value or variable and each one is delimited by a comma.
```js
// We can put in any value, variable, or even another array
var reallyAnything = [0, 1, true, false, "Hackschool", [3, 4], isFun]
```
(Throwing different types in an Array is not recommended!) To access a value in an array we use brackets and the position of that value in it (_Important: We count from 0_).
```js
reallyAnything[0] // returns 0
reallyAnything[4] // returns "Hackschool"
reallyAnything[5] // returns [3 , 4]
reallyAnything[6] // returns true (what?)
```