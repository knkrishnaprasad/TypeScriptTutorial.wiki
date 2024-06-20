### Basic Type
### 1. Description
1. **Type Script**: is the static type language, It means the type script code is checked at compile time.
 >> Benefits Included:
  * Self-documenting.
  * Catch errors in development time.
  * Great for team development..
2. **Java Script**: is the Dynamic type language, It means the code is checked at runtime

### 2.  Data Type
TypeScript offers several data types to ensure type safety and improve code reliability. Here's a breakdown of some common data types with examples:

#### 1. Basic Types:

* **string**: Represents textual data.

> * Example: let name: string = "Alice";

* **number**: Represents numeric values (including integers and decimals).

> * Example: let age: number = 30;

* **boolean**: Represents logical values (true or false).

> * Example: let isLoggedIn: boolean = true;

Structural Types:

#### 2. **Array**: Represents an ordered collection of items of the same or compatible types.

> * Example: let fruits: string[] = ["apple", "banana", "orange"];

#### 3. **Tuple**: Represents a fixed-length array where each element has a specific type.

> * Example: let person: [string, number] = ["Bob", 25]; (name: string, age: number)

#### 4. **Enum (Enumeration)**: Represents a set of named constant values.

> * Example: enum Color { Red, Green, Blue } (Color.Red, Color.Green, etc.)

#### 5. **Any**: While not recommended for frequent use, the any type allows assigning any value to a variable, bypassing type checking.

> * Example: let userInput: any = prompt("Enter a value"); (Use with caution)

#### 6. **User-Defined Types:**

* **Interfaces**: Define the structure (properties and methods) of an object.

> * Example:
```
interface Product {
  name: string;
  price: number;
}

let shirt: Product = { name: "T-shirt", price: 19.99 };

```
* **Classes**: Create blueprints for objects with properties and methods.

> * Example:
```
class User {
  name: string;
  age: number;

  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }

  greet() {
    console.log("Hello, my name is", this.name);
  }
}

let user1 = new User("Alice", 30);
user1.greet();

```
