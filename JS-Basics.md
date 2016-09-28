# JavaScript Basics
Welcome to our Hackschool! This wiki entry is meant to accompany our introduction to JavaScript (JS). We will discuss the code examples given here. If you get stuck or need a reminder, look here.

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
Variables store all kinds of values. 
```js
var participants = 5; // Declares a variable named 'winners' and assigns the number '2' to it
var name = "Hackschool"; // Here we assign a string of characters 'H-a-c-...' to the variable

var isFun; // This only declares a variable
isFun = true; // And this assigns a truth value to the variable
```
We _declare_ a variable with `var`, we give it a name, and then _assign_ (using `=`) any of the JavaScript data types (numbers, strings, truth values, arrays, and objects).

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

## Objects
If we have complex data, we use _objects_. 
```js
var hackschool = {
  topic: "JS & Chatbots",
  instructors: ["Hendrik", "Willi"],
  participants: 8
};
```
Objects are denoted with curly brackets (`{ }`). They contains pairs of properties and values (e.g., _topic_ is a property, "JS & ..." is a value). A value can be any JS data type (including Arrays). Property/value pairs are delimited by commas. 

We access properties by writing our object's name, `.`, and then our property's name. We can also assign new properties after creating the object. 
```js
hackschool.topic  // Returns 'JS & Chatbots'
hackschool.makesSense = false; // Assings false to the new (!) property 'makesSense'
```
The expressive power of objects comes once we nest objects and arrays inside each other.
```js
var myFriends = [ // An array of objects
  {
    name: "Martha",
    year: 1989,
    // Objects can contain other arrays
    likes: ["Skittles", "M&M's (the blue ones)"]
      // And objects can contain other objects
    favoriteBook: {
      title: "The Catcher in the Rye",
      year: 1951
    }
  }, {
    name: "McLovin",
    year: 1995,
    likes: ["Cats", "Dogs"],
    favoriteBook: {
      title: "You Don't Know JS: Up & Going",
      year: 2015
    }
  }
];
```
To access values in nested objects we use familiar notation:
```js
myFriends[0].likes[0] // Returns 'Skittles'
myFriends[0].favoriteBook.title // Return 'The Catcher...'
```