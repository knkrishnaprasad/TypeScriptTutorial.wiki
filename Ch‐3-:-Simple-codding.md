## Example - 1

**Main program :** 

main.ts

```
console.log("First Code")
//define
let no1 = 10
let no2 = '20' // string
let no3 = 30

//out
console.log("Sum - 1 = no1 + no2  : number + string" )
console.log(no1+no2)

console.log("Sum - 2  = no1 + no2 + no3  : number + string + number ")
console.log(no1+no2+no3)

console.log("Sum - 3  = no1 + no3 : number + number ")
console.log(no1+no3)

```
**Compiled js**

main.js
```
"use strict";
console.log("First Code");
//define
let no1 = 10;
let no2 = '20'; // string
let no3 = 30;
//out
console.log("Sum - 1 = no1 + no2  : number + string");
console.log(no1 + no2);
console.log("Sum - 2  = no1 + no2 + no3  : number + string + number ");
console.log(no1 + no2 + no3);
console.log("Sum - 3  = no1 + no3 : number + number ");
console.log(no1 + no3);
```
**Output console**

console window in the browser [Ctrl+Ins+i]

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/d22b0ec2-093e-408c-ac03-ca4aea4b9b9a)


## Example - 2 

Another way of the method to define memory variables. using ES5 setting in tsconfig

**Main program :** 

pro1.ts

```
console.log("Example -2")
//define
let no1: number = 100
let no2: string = '200' // string
let no3: number = 300

//out
console.log("Sum - 1 = no1 + no2  : number + string" )
console.log(no1+no2)

console.log("Sum - 2  = no1 + no2 + no3  : number + string + number ")
console.log(no1+no2+no3)

console.log("Sum - 3  = no1 + no3 : number + number " + (no1+no3))
console.log(no1+no3)
```
**Compiled js**

pro1.js
```
"use strict";
console.log("Sec. Code");
//define
var no1 = 100;
var no2 = '200'; // string
var no3 = 300;
//out
console.log("Sum - 1 = no1 + no2  : number + string");
console.log(no1 + no2);
console.log("Sum - 2  = no1 + no2 + no3  : number + string + number ");
console.log(no1 + no2 + no3);
console.log("Sum - 3  = no1 + no3 : number + number " + (no1 + no3));
console.log(no1 + no3);
```
**Output console**

console window in the browser [Ctrl+Ins+i]

 
![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/f19c59b7-f4df-42a9-9105-387113d76433)

