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

## Example - 3 (TypeScript best ex.)

Best example for the TypeScript.

Main Program.

**Pro1.ts**
```
console.log("Sec. Code")
//define
let no1: number = 300
let no2: string = '200' // string
let no3: number = 100

//out
console.log("Sum - 1 = no1 + no2  : number + string" )
console.log(no1+no2)

console.log("Sum - 2  = no1 + no2 + no3  : number + string + number ")
console.log(no1+no2+no3)

console.log("Sum - 3  = no1 + no3 : number + number " + (no1+no3))
console.log(no1+no3)

console.log("Div - 1 = no1 / no2  : number / string" )
console.log(no1 / no2)
console.log("Mul - 1 = no1 * no2  : number * string" )
console.log(no1 * no2)

console.log("Div - 2  = no1 / no2 / no3  : number / string / number ")
console.log(no1 / no2 / no3)
console.log("Mul - 2  = no1 * no2 * no3  : number * string * number ")
console.log(no1 * no2 * no3)


console.log("Div - 3  = no1 / no3 : number / number " + (no1 / no3))
console.log(no1 / no3)
console.log("Mul - 3  = no1 * no3 : number * number " + (no1 * no3))
console.log(no1 * no3)

```

JavaScrip file : pro1.js : ES2023
```
"use strict";
console.log("Sec. Code");
//define
var no1 = 300;
var no2 = '200'; // string
var no3 = 100;
//out
console.log("Sum - 1 = no1 + no2  : number + string");
console.log(no1 + no2);
console.log("Sum - 2  = no1 + no2 + no3  : number + string + number ");
console.log(no1 + no2 + no3);
console.log("Sum - 3  = no1 + no3 : number + number " + (no1 + no3));
console.log(no1 + no3);
console.log("Div - 1 = no1 / no2  : number / string");
console.log(no1 / no2);
console.log("Mul - 1 = no1 * no2  : number * string");
console.log(no1 * no2);
console.log("Div - 2  = no1 / no2 / no3  : number / string / number ");
console.log(no1 / no2 / no3);
console.log("Mul - 2  = no1 * no2 * no3  : number * string * number ");
console.log(no1 * no2 * no3);
console.log("Div - 3  = no1 / no3 : number / number " + (no1 / no3));
console.log(no1 / no3);
console.log("Mul - 3  = no1 * no3 : number * number " + (no1 * no3));
console.log(no1 * no3);

```

Outuput : Console from Browser 

Ex-1

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/ef6b0f0e-f86d-4d82-ab90-546f656d847f)



## Example - 4 

Compile without warning and error of the current code.

**Main Program**

pro1.ts

```
console.log("Example 4")
//define
let n1: number = 300
let n2: number = 200
let n3: number = 100

//out
console.log("Sum - 1 = n1 + n2  : number + string" )
console.log(n1+n2)

console.log("Sum - 2  = n1 + n2 + n3  : number + string + number ")
console.log(n1+n2+n3)

console.log("Sum - 3  = n1 + n3 : number + number " + (n1+n3))
console.log(n1+n3)

console.log("Div - 1 = n1 / n2  : number / string" )
console.log(n1 / n2)
console.log("Mul - 1 = n1 * n2  : number * string" )
console.log(n1 * n2)

console.log("Div - 2  = n1 / n2 / n3  : number / string / number ")
console.log(n1 / n2 / n3)
console.log("Mul - 2  = n1 * n2 * n3  : number * string * number ")
console.log(n1 * n2 * n3)

console.log("Div - 3  = n1 / n3 : number / number " + (n1 / n3))
console.log(n1 / n3)
console.log("Mul - 3  = n1 * n3 : number * number " + (n1 * n3))
console.log(n1 * n3)

```

Java script

pro1.js

```
"use strict";
console.log("Example 4");
//define
let n1 = 300;
let n2 = 200;
let n3 = 100;
//out
console.log("Sum - 1 = n1 + n2  : number + string");
console.log(n1 + n2);
console.log("Sum - 2  = n1 + n2 + n3  : number + string + number ");
console.log(n1 + n2 + n3);
console.log("Sum - 3  = n1 + n3 : number + number " + (n1 + n3));
console.log(n1 + n3);
console.log("Div - 1 = n1 / n2  : number / string");
console.log(n1 / n2);
console.log("Mul - 1 = n1 * n2  : number * string");
console.log(n1 * n2);
console.log("Div - 2  = n1 / n2 / n3  : number / string / number ");
console.log(n1 / n2 / n3);
console.log("Mul - 2  = n1 * n2 * n3  : number * string * number ");
console.log(n1 * n2 * n3);
console.log("Div - 3  = n1 / n3 : number / number " + (n1 / n3));
console.log(n1 / n3);
console.log("Mul - 3  = n1 * n3 : number * number " + (n1 * n3));
console.log(n1 * n3);

``` 

**Output**

index.html

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Ex-1</title>
    <style>
        body { background-color: #000;}
    </style>
    <script src="js/pro1.js" defer></script>
</head>

<body>
    
</body>
</html>
```

**Output**

Console

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/b5cb97aa-f7a9-4e66-9f84-cc2b1f5a3b90)


## noEmitError

If type script has an error and not meet the standard of TypeScipt, it will not create the .js file in the <js> folder  

> 1. go to the tsconfig.json
> 2. change the setting 
```
"noEmitOnError": true,
```

after saving the pro2.ts: it will not able to compile and not able to generate the pro2.js or other js files.

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/612b2996-9864-45a3-99f5-2796ea092440)

******OR******

make the setting tsconfig.json commented. : overriding the tsconfig.jeson

```
// "noEmitOnError": true,
```

and run the ts command in the terminal pc.

```
tsc --oEmitOnError  -w
```

- this is also same effect.



