## [Typescript] Basic Types
* Boolean
```typescript
let boolVar1: boolean = false;
let boolVar2: boolean = true;
```  
* Number
```typescript
let decVar: number = 10;
let hexVar: number = 0xA;
let binVar: number = 0b11;
let octVar: number = 0o11;
```   
* String
```typescript
let constStr1: string = 'Single quotes string';
let constStr2: string = "Double quotes string";

let subStr1 = "string A";
let subStr2 = "string B";
let concateStr = subStr1 + ' ' + subStr2;

let numVar: number = 10;
let strVar: string = "Hello";
let interpolatedStr1: string = `${strVar} Interpolate ${numVar}`;
```  
* Array
```typescript
let arr1: number[] = [1, 2, 3];
let arr2: Array<number> = [4, 5, 6];
```
* Tuple
```typescript
let tupleVar: [string, number, boolean];
tupleVar = ['Hello', 123, true];
console.log(tupleVar[0]);
console.log(tupleVar[1]);
console.log(tupleVar[2]);
```  
* Enum
```typescript
enum Color {RED, GREEN, BLUE}
enum Animal {DOG = 1, CAT, HORSE}
enum Traffic {PLANE, CAR, SHIP}
let c: number = Color.GREEN;
let c_name: string = Color[c];
let a: number = Animal.CAT;
let a_name: string = Animal[a];
let t = Traffic.SHIP;
let t_name: string = Traffic[t];
```  
* Any
```typescript
let convertableVar: any = 123;
convertableVar = "convert to a string";

let pyList: any[] = [1, true, "free"];
console.log(pyList[2]);
```  
* Void
```typescript  
// Used in void return function
function sayHello(): void {
    console.log("hello");
}
sayHello();

// For variable declaration, basically not useful
let voidVar: void = undefined; // or null
```  
* Null and Undefined
```typescript
let aNumberVar: number = null;
let anotherNumberVar: number = undefined;
```
* Never
```typescript
function error(message: string): never {
    throw new Error(message);
}
error("fatal");
```   
* Type Assertions
```typescript
let aAnyVar: any = "this is a book";
let aAnyVarLen: number = (<string>aAnyVar).length;

let anotherAnyVar: any = "that is a pen";
let anothrerAnyVarLen: number = (anotherAnyVar as string).length;
```  