* var Declarations
  * Basic usage  
  ```typescript
    var a = 10;
  ```  
  * Declare a variable inside of a function
  ```typescript
    function f() {
      var message = "Hello, world!";
      return message;
    }
  ```  
  * Access variables within other functions
  ```typescript
    function f() {
      var a = 10;
      return function g() {
          var b = a + 1; // 10 + 1
          return b;
      }
    }
    
    var g = f(); // if g is called once f is done running, it will be able to access and modify a
    g(); // returns '11'
  ```  
  * Another example
  ```typescript
    function f() {
      var a = 1;
      a = 2;
      var b = g();
      a = 3;

      return b;

      function g() {
          return a;
      }
    }

    f(); // returns '2'
  ```  
  * Scoping rules
  ```typescript
    function f(shouldInitialize: boolean) {
      if (shouldInitialize) {
          var x = 10;
      }

      return x;
    }

    f(true);  // returns '10'
    f(false); // returns 'undefined'
  ```  
  * Another Scope Example
  ```typescript
    function sumMatrix(matrix: number[][]) {
      var sum = 0;
      for (var i = 0; i < matrix.length; i++) {
          var currentRow = matrix[i];
          for (var i = 0; i < currentRow.length; i++) {
              sum += currentRow[i];
          }
      }
      return sum;
    }
  ```
    * The inner for-loop will accidentally overwrite the variable i because i refers to the same function-scoped variable
  
  * Variable Capturing Quirks
  ```typescript
    for (var i = 0; i < 10; i++) {
      setTimeout(function() { console.log(i); }, 100 * i);
    }
    /* Output:
      10
      10
      10
      10
      10
      10
      10
      10
      10
      10
    */
  ```
    * Every function expression we pass to setTimeout actually refers to the same i from the same scope
    * setTimeout will run a function after some number of milliseconds, but only <b>after the for loop has stopped executing</b>
      * By the time the for loop has stopped executing, the value of i is 10
      * Each time the given function gets called, it will print out 10
    * A common work around is to use an IIFE - an Immediately Invoked Function Expression
    ```typescript
      for (var i = 0; i < 10; i++) {
        // capture the current state of 'i' by invoking a function with its current value
        (function(i) {
           setTimeout(function() { console.log(i); }, 100 * i);
        })(i);
      }
    ```  
* let Declarations
  * Basic Usage
  ```typescript
    let hello = "Hello!";
  ```
  * Block-scoping
    * block-scoped variables are not visible outside of their nearest containing block or for-loop
    ```typescript
      function f(input: boolean) {
        let a = 100;
        if (input) {
          let b = a + 1;
          return b;
        }
        return b; // Error: 'b' doesn't exist here
      }
    ```  
    * In a catch clause
    ```typescript
    try {
       throw "oh no!";
    } catch (e) { 
       console.log("Oh well.");
    }
    console.log(e); // Error: 'e' doesn't exist here
    ```
    * Can’t be read or written to before they’re actually declared
    ```typescript
      a++; // illegal to use 'a' before it's declared;
      let a;
    ```
    * Another example
    ```typescript
     function foo() {
        // okay to capture 'a'
        return a;
     }

     // illegal call 'foo' before 'a' is declared, runtime should throw an error here
     foo();
     let a;
    ```
  * Re-declarations and Shadowing
  ```typescript
    function f(x) {
      var x;
      var x;
       if (true) {
          var x;
       }
    }
  ```  
    * All declarations of x actually refer to the same x and it works
  ```typescript
   let x = 10;
   let x = 20; // error: can't re-declare 'x' in the same scope
  ```  
  ```typescript  
   function f(x) {
      let x = 100; // error: interferes with parameter declaration
   }
  ```
  ```typescript
   function g() {
     let x = 100;
     var x = 100; // error: can't have both declarations of 'x'
   }
  ```
  ```typescript
    function sumMatrix(matrix: number[][]) {
      let sum = 0;
      for (let i = 0; i < matrix.length; i++) {
          var currentRow = matrix[i];
          for (let i = 0; i < currentRow.length; i++) {
              sum += currentRow[i];
          }
      }
      return sum;
    }
  ```  
  * Block-scoped variable capturing
  ```typescript
   function theCityThatAlwaysSleeps() {
     let getCity;
     if (true) {
        let city = "Seattle";
        getCity = function() {
            return city;
        }
      }
      return getCity();
   }
  ```
  ```typescript
    for (let i = 0; i < 10 ; i++) {
      setTimeout(function() { console.log(i); }, 100 * i);
    }
    /* Output
     0
     1
     2
     3
     4
     5
     6
     7
     8
     9
    */
  ```  
  
* const Declarations
  * Basic Usage
  ```typescript
   const numLivesForCat = 9;
  ``` 
  ```typescript
   const numLivesForCat = 9;
   const kitty = {
      name: "Aurora",
      numLives: numLivesForCat,
   }
   // Error
   kitty = {
      name: "Danielle",
      numLives: numLivesForCat
   };
   // all "okay"
   kitty.name = "Rory";
   kitty.name = "Kitty";
   kitty.name = "Cat";
   kitty.numLives--;  
  ```  
  
* Advanced Usage of let Declarations
  * Destructuring/ Dereference
    * Array Destructuring
    ```typescript
     let input = [1, 2];
     let [first, second] = input;
     console.log(first); // outputs 1
     console.log(second); // outputs 2
     //first = input[0];
     //second = input[1];
    ```
    * Destructuring Already-declared Variables
    ```typescript
     // swap variables
     [first, second] = [second, first];
    ```
    * Destructuring Parameters to a Function
    ```typescript
     function f([first, second]: [number, number]) {
       console.log(first);  // 1
       console.log(second); // 2
     }
     f([1, 2]);
    ```
    * Create a Variable for the remaining items in a list using the syntax <b>...</b>
    ```typescript
      let [first, ...rest] = [1, 2, 3, 4];
      console.log(first); // outputs 1
      console.log(rest); // outputs [ 2, 3, 4 ]
    ```
    * Ignore trailing elements you don’t care about
    ```typescript
     let [first] = [1, 2, 3, 4];
     console.log(first); // outputs 1
    ```
    ```typescript
     let [, second, , fourth] = [1, 2, 3, 4];
     // second = 2
     // fourth = 4
    ```  
    * Object Destructuring
    ```typescript
     let o = {
        a: "foo",
        b: 12,
        c: "bar"
     };
     let { a, b } = o; // a, b = o.a and o.b
    ```  
    * Assignment without Declaration
    ```typescript
      ({ a, b } = { a: "baz", b: 101 });
      // surround this statement with parentheses
    ```
    * Create a Variable for the Remaining Items in an Object using the Syntax <b>...</b>
    ```typescript
      let { a, ...passthrough } = o;
      let total = passthrough.b + passthrough.c.length;
    ```
  * Property Renaming
  ```typescript
   let { a: newName1, b: newName2 } = o;
   // read a: newName1 as “a as newName1”
   // let newName1 = o.a;
   // let newName2 = o.b;
  ```
  ```typescript
   let { a, b }: { a: string, b: number } = o;
  ```  
  * Default values
  ```typescript
   function keepWholeObject(wholeObject: { a: string, b?: number }) {
     let { a, b = 1001 } = wholeObject;
   }
  ```
  * Function Declarations
  ```typescript
   type C = { a: string, b?: number }
   function f({ a, b }: C): void {
      // ...
   }
  ```
  ```typescript
   function f({ a, b } = { a: "", b: 0 }): void {
    // ...
   }
   f(); // ok, default to { a: "", b: 0 }
  ```
  ```typescript
   function f({ a, b = 0 } = { a: "" }): void {
      // ...
   }
   f({ a: "yes" }); // ok, default b = 0
   f(); // ok, default to { a: "" }, which then defaults b = 0
   f({}); // error, 'a' is required if you supply an argument
  ```
  * Spread
    * Spread an array into another array, or an object into another object
    ```typescript
      let first = [1, 2];
      let second = [3, 4];
      let bothPlus = [0, ...first, ...second, 5]; // shallow copy
      //bothPlus = [0, 1, 2, 3, 4, 5]
    ```
    ``` typescript
     let defaults = { food: "spicy", price: "$$", ambiance: "noisy" };
     let search = { ...defaults, food: "rich" };
     // default = search = { food: "rich", price: "$$", ambiance: "noisy" }
    ```
    ```typescript
     class C {
       p = 12;
       m() {  }
     }
     let c = new C();
     let clone = { ...c };
     clone.p; // ok
     clone.m(); // error!
    ```