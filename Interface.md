* Simple example:
```typescript
  function printLabel(labelledObj: { label: string }) { // only only property is used
    console.log(labelledObj.label);
  }
  let myObj = {size: 10, label: "Size 10 Object"};
  printLabel(myObj); // pass myObj which contains 2 properties to printLabel()
```
```typescript
  interface LabelledValue {
    label: string;
  }
  function printLabel(labelledObj: LabelledValue) { // labelledObj is an interface
    console.log(labelledObj.label);
  }
  let myObj = {size: 10, label: "Size 10 Object"};
  printLabel(myObj);
```
  * Conclustion
    * The type-checker does not require that these properties come in any sort of order
    * The properties the interface requires are present and have the required type, then it's allowed
  
* Optional Properties
  * Interfaces with optional properties are written similar to other interfaces
  * Each optional property denoted by a ? at the end of the property name in the declaration
  * The advantage of optional properties is that you can describe these <b>possibly available properties</b> while still also <b>preventing use of properties that are not part of the interface</b>
```typescript
  interface SquareConfig {
    color?: string;
    width?: number;
  }
  function createSquare(config: SquareConfig): {color: string; area: number} {
    let newSquare = {color: "white", area: 100};
    if (config.color) {
        newSquare.color = config.color;
    }
    if (config.width) {
        newSquare.area = config.width * config.width;
    }
    return newSquare;
  }
  let mySquare = createSquare({color: "black"});
```
```typescript
  interface SquareConfig {
    color?: string;
    width?: number;
  }
  function createSquare(config: SquareConfig): { color: string; area: number } {
    let newSquare = {color: "white", area: 100};
    if (config.color) {
        // Error: Property 'clor' does not exist on type 'SquareConfig'
        newSquare.color = config.clor;
    }
    if (config.width) {
        newSquare.area = config.width * config.width;
    }
    return newSquare;
  }
  let mySquare = createSquare({color: "black"});
```
* Readonly Properties
```typescript
  interface Point {
    readonly x: number;
    readonly y: number;
  }
  let p1: Point = { x: 10, y: 20 };
  p1.x = 5; // error!
```
```typescript
  // TypeScript comes with a ReadonlyArray<T> type that is the same as Array<T> with all mutating methods removed
  // You can make sure you don’t change your arrays after creation
  let a: number[] = [1, 2, 3, 4];
  let ro: ReadonlyArray<number> = a;
  ro[0] = 12; // error!
  ro.push(5); // error!
  ro.length = 100; // error!
  a = ro; // error!
  a = ro as number[]; // ok!
```  
  * readonly vs const
    * Variables use const whereas properties use readonly
  
* Excess Property Checks
```typescript
  interface SquareConfig {
    color?: string;
    width?: number;
  }
  function createSquare(config: SquareConfig): { color: string; area: number } {
    // ...
  }
  /* Notice the given argument to createSquare is spelled colour instead of color.
     In plain JavaScript, this sort of thing fails silently.
     TypeScript takes the stance that there’s probably a bug in this code.
     So we will get "error: 'colour' not expected in type 'SquareConfig'"
  */
  let mySquare = createSquare({ colour: "red", width: 100 });
  /* Workarounds:
     1. Type conversion: let mySquare = createSquare({ width: 100, opacity: 0.5 } as SquareConfig);
     2. Flexible interfaces:
          interface SquareConfig {
            color?: string;
            width?: number;
            [propName: string]: any;
          } 
     3. Assign the object to another variable
          let squareOptions = { colour: "red", width: 100 };
          let mySquare = createSquare(squareOptions);
  */
```