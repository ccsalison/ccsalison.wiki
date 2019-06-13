# Syntax

* camelCase
* `_privateVariable`
* can code concisely if key and value are the same
`//` in line comments \
`/*   */` multi-line comment\
* back ticks can do multi-line string with new line

### Ways to declare variable
* `var myName = "Beau";`
>-declare a variable `myName` and initialized/assigning to string `Beau`\
>-globally throughout the whole program
* `let ourName = "free";` 
>-only within the scope where you declare that
>-does not let you declare twice
* `const pi =3.14;`
- constant, variable that can never change

`console.log(a)` print variable a, if a is a variable, will print the value

### Concatenate strings
> `var c = "I am a";` \
> `c = c + " String!";` \
> I am a String!

### Incrementing/Decrementing
`myVar = myVar -1;` \
`myVar--;`

### Compound addition
`a += 12;` same as `a = a + 12;`

### Escape characters
* `\"`
* single quotes will be escaped

### Functions
`function myAdd(){`\
`  console.log("Hi);`\
`}`\
\
`myAdd();`

# Concepts

## Data types
* `undefined`
* `null` nothing
* `boolean`
* `string`
* `symbol`immutable primitive value that is unique
* `number`
* `object` can store a lot of key value pairs

**In all loops:**
* `break` leaves the loop.
* `continue` starts a new loop iteration.

**And (&&)**
* If the first operand is falsy, return it. Otherwise, return the second operand.

**Or (||)**
* If the first operand is truthy, return it. Otherwise, return the second operand.

## Array
### Nested array/multi-dimensional array
`var myArray = [["James",20],["Alison",18]]` \
`console.log(myArray[0][0])` prints James
`muFunction(myArray);` passing array into a function\
`var ourArray = [];`initialize `ourArray` as an empty array

### 8 Methods
* ** map**
take the array and have some operation then put the new thing back in the same place

* ** filter**
checks with given condition if the array object fits the condition? put back array: not put back in the array;

* ** reduce**
do something with the array and pass it along to the next iteration in the array

* ** some**
check condition and return boolean if any of array fits the conditions

* ** every**
check condition and return boolean if ALL of array fits the conditions

* ** find**
find if array exist? return the array:return undefined;

* ** findIndex**
like *find*, but instead of returning the item, it will return the index, if not found return -1

* ** forEach**
loop through each index of the array

## Switch
* Uses strict equality-cares about type
`case 1: `\
__`<do something>`\
__`break;`\
`default:`\
__`<do something>`\
__`break;`

## Objects
`var myObject = {`\
__`"myProperty": "myValue"`\
__`"my property": "my value"`\
`};`

* `myObject.myProperty` accessing the property value in the myObject with dot notation
* `myObject["my property"]` accessing the property value in the myObject with bracket notation, needs quotes (single or double is fine). **Bracket notation has to be used when there is space in the object**.
* `myObject.newProperty`adding a new property in myObject
* `delete myObject.newProperty`delete a property (in this case, `newProperty`) in the object

### Use destructuring assignment to assign variables from objects
`var voxel = {x:3.6};`\
`const {x : a} = voxel;` get the value of `x` in the object `voxel` and copy its value into `a`\
**Nested objects**\
`var weather = {today:{mix: 72, max: 83}};`\
`{today: {max: maxOfToday}} = weather;` destructured twice\
* can use destructuring assignment to assign variables from arrays (3:01:58)
`const [,, ...arr] = list;`use destructuring assignment with the rest operator to remove first two element


## Conditional (Ternary) Operator
`return <condition> ? <true case> : <false case>;`

## Function
### Anonymous function
`var myFunc = function(){<...>}` same as `var myFunc = () =>{<...>}`

## Rest operator
`function myFunc(...args)`passing variable number of parameters into function

## Spread operator
* By default `arr2 = arr1` means assigning `arr2` as `arr1` by reference, changing `arr1` will reflect on `arr2`
use the spread operator to evaluate arrays in-place\
`arr2 = [...arr1]` means `arr2` is a copy of content of `arr1`

## Return
`return <something exist> || <if something DNE>`

## Error handling
* `try{}` test a block of codes for error
* `catch{}` lets you handle the error
* `finally{}` lets you execute code after trying catch regardless of the results, will always run
* `throw{}` lets you create custom errors

## Import and Export
* `import <variable/functions> from "./<file>"` doesn't need extension `.js` because it is assumed, `./` is needed sometimes if it is in the same directory
* `export` functions or variables so that it is reusable in other file
* `import * as <object name> from "<filename>"` arterisk `*` can act as wild card
* `export default`create an export fallback with export default, exporting only one thing in the file, doesn't need to put double quote at the import statement since it is the only import object from the file

# Javascript Libraries
* `<variable>.length` find length of string \
* `Math.random();` generates random number\
* `Math.floor(Math.random() * 20);` generates random whole number between 0 to 19\
* `parseInt();`takes a string and return an integer\
* `parseInt( str, <base>);`takes a string and return an integer with <base>\
* `Object.freeze(<object wanted to freeze or not want it to be mutable);`

## Array
* `newArray.push(["Good"]);` pushes the word Good into the end of the array
* `newArray.pop();` pops last element/array from the (multi-dimensional) array
* `newArray.shift();` pops first element/array from the (multi-dimensional) array
* `newArray.unshift(["Good"]);` pushes the word Good into the beginning of the array
* `JSON.stingify()` change array into string so that can be printed on screen
* `myObject.hasOwnProperty()` 

# Commonly used
`for(var i = 0; i<myarr.length;i++){}`

# Useful functions
`nums.sort((a, b) => a - b)` equals to `return a-b` sort array in ascending order

# References
* https://www.youtube.com/watch?v=PkZNo7MFNFg
* https://www.youtube.com/watch?v=cFTFtuEQ-10
* https://www.youtube.com/watch?v=Urwzk6ILvPQ
* https://www.youtube.com/watch?v=1JsJx1x35c0