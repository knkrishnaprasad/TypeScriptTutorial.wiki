### 1. Application Folder Structure.
> The following structure should be maintained professionally for larger-scale projects.
```mermaid
graph LR
    A[project] --> B[buid]
    A[project] --> C[src]
    A[project] --> D[doc]

    B[build] --> B1[index.html]
    B[build] --> B2[js]
    B2[js] --> B21[main.js]
    
    C[src] --> C1[main.ts]
    
```

### 2. **tsconfig.json setup** 

> **2.1. Setting and config.**
>> go to the console window [Ctrl+`]
```
tsc --init
```
this will create the tsconfig.json in the root folder project.

Refer below:

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/97f6e615-8a35-48a9-9aa7-270a3fb5fe61)


> **2.2. Set the /src** folder 

> the tnsconfig.json : 
1. update ```"rootDir": "./src" ```

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/5198341a-82ee-4867-9abc-0f6e05a5db81)

2. update ```"outDir": "./build/js", ```

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/6888085e-8295-4a85-af3c-634480033455)

> **Recompile again** "It will create main.js in the <build>/<js> directory by compiling all .js files from all the .ts files. If we create a new .ts file, it will automatically create a corresponding .js file under the <build>/<js> directory."


``` tsc -w ```

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/b2fb6399-d20f-4ecf-864f-b5b23f0e9406)

> Creating a new test.ts into the <src> folder and the test the <js> folderthe test.js should create.

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/f12e9ac0-a905-4221-854b-c44a53ca7118)


**Set The browser compatibility Java Script.**

- Set the JavaScript language version for emitted JavaScript and include compatible library declarations. 

in tsconfig.json

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/bb96aef6-9f91-4ce3-81aa-6b10f85c4ecb)


es2025 or es2016 : is the latest.
es5 : is the old.

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/90884066-408e-465b-814d-f4312b6edced)

example: 
es2025 or es2016 : 
```
"use strict";
let user_name = "krishna Prasad";
console.log(user_name);
```
es5 : is the old.
```
"use strict";
var user_name = "krishna Prasad";
console.log(user_name);
```

**Delete .ts file** : what 
- if we delete the .ts file it will not auto delete the .js file : it should do manually.

ex. we are deleted the test.ts but the test.js is not deleted automatically from <build> --> <js> folder.

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/afc008ff-3a3d-4ec0-bd7d-486dd44f79c4)

**If .ts not created in <src> folder it will not create .js automatically in <js> folder.**

ex: we are created the root.ts outside of <src> folder. the root.js is create next to the main project folder.

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/fd301a1c-ec79-457b-867a-6da62a5daf13)

to avoiding this we need to make setup in tsconfig.json


- go to the **tsconfig.json** setting
- go to the end of the file and add following lines.
```
}
,
  "include": [
    "src"
  ]
```
![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/68c4e57d-9aa0-4edb-b52b-7b77e00af4bd)


- Save the config file and test it. to create any .ts file into the root folder and test.

![image](https://github.com/knkrishnaprasad/TypeScriptTutorial/assets/15904916/64dacdc3-e8f0-4118-9ce6-f19c56b9aa7e)

- Now typescript ignoring the .ts file and not compile and not create .js file.



