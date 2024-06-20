### 1.Welcome to the TypeScript 

A Tutorial from beginner to advance wiki!

TypeScript is a programming language developed and maintained by Microsoft. It is a superset of JavaScript, meaning that it builds on top of JavaScript by adding additional features and capabilities. Here are some key aspects of TypeScript:

> **Static Typing:** TypeScript introduces optional static typing to JavaScript. This means that you can define types for variables, function parameters, and return values. This helps catch errors at compile time rather than at runtime.

> **Type Inference:** Even if you don't explicitly define types, TypeScript can infer them based on the assigned values. This helps in maintaining type safety without always requiring explicit type annotations.

> **Advanced Type Features:** TypeScript supports interfaces, enums, generics, tuples, and more advanced type constructs, which enable more robust and scalable code design.

> **Compatibility with JavaScript:** All JavaScript code is valid TypeScript code. You can gradually adopt TypeScript in your JavaScript projects without rewriting existing code.

> **Transpiling to JavaScript:** TypeScript code is compiled (or transpiled) into plain JavaScript, which can be run in any environment that supports JavaScript. This includes browsers, Node.js, and other JavaScript runtime environments.

> **Enhanced Tooling and IDE Support:** TypeScript improves developer productivity with better tooling support, including code completion, navigation, and refactoring. Popular IDEs like _Visual Studio Code provide excellent support for TypeScript._

> **Large Community and Ecosystem:** TypeScript has a growing community and a rich ecosystem of libraries and frameworks that support it, such as Angular, which is built with TypeScript.

>  **Improved Code Maintainability:** By using TypeScript's type system and additional features, developers can write more maintainable and less error-prone code, making it easier to work on large codebases.


### 2. **Primary Setup**
OS: Ubuntu 22.04.4 LTS or any latest version with LTS.

**1. Setup the Last VS Code.**
   > Follow the link : https://code.visualstudio.com/download
        

**2. To Install NodeJS**
   > Follow the link : https://nodejs.org/en/download/package-manager

**3. VS Code Extensions:**
   > Launch a development local Server with live reload feature for static & dynamic pages : **Live Server v5.7.9**

### 3. Example:

**Install typescript in VS-Code IDE.** go to the Terminal window (using the keyboard shortcut: **Ctrl + `** - Back tick ) and type following command. In few second it will install. Now its ready for coding playground.

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/c2f2dd77-ec2f-441c-b006-f18afd55f833)


**Ex-1**

[Step-1]
> TypeScript code: main.ts  - the extensio should be .ts
```
let user_name = "krishna Prasad"
console.log(user_name)
```
[Step-2]
> go to the Terminal window (Ctrl+`)

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/46330910-5197-4148-8f4b-56bf6c5499e9)

```
tsc main.ts
```
or 
```
tsc main.ts main.js
```
[Step-3]
> file index.html : create a html file and add script **main.js**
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
    <script src="main.js" defer></script>
</head>

<body>
    
</body>
</html>
```
[Sep-4]

- Run the application by clicking "Go Live" : 
![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/5947aba3-c1d2-40bc-a84c-248c402958dd)

- In browser runtime application go to the Console window using CTRL+INS+i 

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/5346d8fe-42a6-4fe1-a101-2598ffee4b3a)


### 4. Go Live Server Installation.

1. Open Visual Code.

2. Click on the Extensions icon 

3. Search Live Server and Install.

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/30e1c38b-b8fe-4c9a-99eb-81a6c07a42eb)


![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/209331e7-4524-46af-8102-8866e04915b9)


