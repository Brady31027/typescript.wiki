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