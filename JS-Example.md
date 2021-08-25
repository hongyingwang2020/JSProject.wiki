**What can JavaScript do?**
1. JavaScript can change HTML content
2. JavaScript can change HTML attributes
3. JavaScript can change CSS style
4. JavaScript can hide HTML elements
5. JavaScript can show hidden HTML elements

**Where to Insert JavaScript**
1. * JavaScript in <head>
2. * JavaScript in <body>
3. * JavaScript in an external file
4. * JavaScript in an external url
5. * JavaScript in an external folder
6. * Where to Explained

** String Concatenation**
1. <script>
1. let text1 = "What a very ";
1. text1 += "nice day";
1. document.getElementById("demo").innerHTML = text1;
1. </script>

***

<script>
1. let answer1 = "It's alright";
1. let answer2 = "He is called 'Johnny'";
1. let answer3 = 'He is called "Johnny"';

document.getElementById("demo").innerHTML =
answer1 + "<br>" + 
answer2 + "<br>" + 
answer3;
</script>

**Str**
1. str.indexOf
2. text.search(/\bLO/i)
3. text.match(/(red|green)/g)

**Num **
1. * var num = 5.56789;  
1. *    
1. * var a = num.toFixed(); // 6  
1. * var b = num.toFixed(2); // 5.57  
1. * var c = num.toFixed(10); // 5.5678900000  
1. *   
1. * var a1 = num.toPrecision(); // 5.56789  
1. * var b1 = num.toPrecision(2); // 5.6  
1. * var c1 = num.toPrecision(10); // 5.567890000  
1. * x.valueOf()
**The Number() Method**
**Number() can be used to convert JavaScript variables to numbers:**
**The parseInt() Method**
parseInt() parses a string and returns a whole number. Spaces are allowed. Only the first number is returned:
**The parseFloat() Method**
parseFloat() parses a string and returns a number. Spaces are allowed. Only the first number is returned:
**Array**
const cars = [];
cars[0]= "Saab";
cars[1]= "Volvo";
cars[2]= "BMW";
const cars = ["Saab", "Volvo", "BMW"];
const person = {firstName:"John", lastName:"Doe", age:46};
document.getElementById("demo").innerHTML = cars;
**Looping Array Elements**
for (let x in person) {
  txt += person[x];
}
**delete Array Elements**
1. const fruits = ["Banana", "Orange", "Apple", "Mango"];
1. delete fruits[0]; 
1. const fruits = ["Banana", "Orange", "Lemon", "Apple", "Mango"];
1. const citrus = fruits.slice(1);

**concatenate Array Elements**
const arr1 = ["Cecilie", "Lone"];
const arr2 = ["Emil", "Tobias", "Linus"];
const arr3 = ["Robin", "Morgan"];
const myChildren = arr1.concat(arr2, arr3);

**concatenate Date Elements**

new Date(year, month, ...) creates a new date object with a specified date and time.
7 numbers specify year, month, day, hour, minute, second, and millisecond (in that order):
Example
const d = new Date(2018, 11, 24, 10, 33, 30, 0);

**Essensial Map() Methods**

1. Method	Description
1. new Map()	Creates a new Map object
1. set()	Sets a value for a key in a Map object
1. get()	Gets a value for a key in a Map object
1. entries()	Returns an array of the key/value pairs in a Map object
1. keys()	Returns an array of the keys in a Map object
1. values()	Returns an array of the values in a Map object
1. Map() Properties
1. Property	Description
1. size	Gets a value for a key in a Map object

**Other Map() Methods --Set()**

Method	Description
1. clear()	        Removes all elements in a Map
1. delete()	Removes an element specified by a key.
1. has()	         Returns true if a key exists.
1. forEach()	Invokes a callback for each key/value pair.

// Create a new Set
const letters = new Set(["a","b","c"]);

// Display set.size
document.getElementById("demo").innerHTML = letters.size;