* Function Types
```typescript
  // named function
  function add(x: number, y: number): number {
    return x + y;
  }
  // anon function
  let myAdd = function(x: number, y: number): number { return x + y; };
```
* We make return type clear by using a fat arrow (=>) between the parameters and the return type
```typescript
  let myAdd: (x: number, y: number) => number =
    function(x: number, y: number): number { return x + y; };
```
* Contextual Typing
```typescript
  // myAdd has the full function type
  let myAdd = function(x: number, y: number): number { return  x + y; };

  // The parameters 'x' and 'y' have the type number
  let myAdd: (baseValue: number, increment: number) => number =
    function(x, y) { return x + y; };
```
* Optional and Default Parameters
```typescript
  function buildName(firstName: string, lastName: string) {
    return firstName + " " + lastName;
  }

  let result1 = buildName("Bob");                  // error, too few parameters
  let result2 = buildName("Bob", "Adams", "Sr.");  // error, too many parameters
  let result3 = buildName("Bob", "Adams");         // ah, just right
```
  * In JS, the above example is right because the default value for each param is undefined
  * In TS, we have to use ? to notate the corresponding param is optional
```typescript
  function buildName(firstName: string, lastName?: string) {
    if (lastName)
        return firstName + " " + lastName;
    else
        return firstName;
  }

  let result1 = buildName("Bob");                  // works correctly now
  let result2 = buildName("Bob", "Adams", "Sr.");  // error, too many parameters
  let result3 = buildName("Bob", "Adams");         // ah, just right
```
* In TS, we can also set a default value to a parameter if the user does not provide one
```typescript
  function buildName(firstName: string, lastName = "Smith") {
    return firstName + " " + lastName;
  }

  let result1 = buildName("Bob");                  // works correctly now, returns "Bob Smith"
  let result2 = buildName("Bob", undefined);       // still works, also returns "Bob Smith"
  let result3 = buildName("Bob", "Adams", "Sr.");  // error, too many parameters
  let result4 = buildName("Bob", "Adams");         // ah, just right
```
```typescript
  function buildName(firstName = "Will", lastName: string) {
    return firstName + " " + lastName;
  }

  let result1 = buildName("Bob");                  // error, too few parameters
  let result2 = buildName("Bob", "Adams", "Sr.");  // error, too many parameters
  let result3 = buildName("Bob", "Adams");         // okay and returns "Bob Adams"
  let result4 = buildName(undefined, "Adams");     // okay and returns "Will Adams"
```
* Rest Parameters
```typescript
  function buildName(firstName: string, ...restOfName: string[]) {
    return firstName + " " + restOfName.join(" ");
  }

  let employeeName = buildName("Joseph", "Samuel", "Lucas", "MacKinzie");
```
```typescript
  function buildName(firstName: string, ...restOfName: string[]) {
    return firstName + " " + restOfName.join(" ");
  }
  // anon function
  let buildNameFun: (fname: string, ...rest: string[]) => string = buildName;
```
* this
```typescript
  let deck = {
    suits: ["hearts", "spades", "clubs", "diamonds"],
    cards: Array(52),
    // createCardPicker is a function that itself returns a function
    createCardPicker: function() {
        return function() {
            let pickedCard = Math.floor(Math.random() * 52);
            let pickedSuit = Math.floor(pickedCard / 13);
            // following line will cause an error
            // because "this" will be set to window instead of deck object
            return {suit: this.suits[pickedSuit], card: pickedCard % 13};
        }
    }
  }
  // A top-level non-method syntax call like this will use "window" for "this"
  let cardPicker = deck.createCardPicker();
  let pickedCard = cardPicker();

  alert("card: " + pickedCard.card + " of " + pickedCard.suit);
```
* To fix the error in the above example, we have to bound to the correct "this" before we return the function
  *  Arrow functions capture the "this" where the function is created rather than where it is invoked
```typescript
  let deck = {
    suits: ["hearts", "spades", "clubs", "diamonds"],
    cards: Array(52),
    createCardPicker: function() {
        // NOTE: the line below is now an arrow function, allowing us to capture 'this' right here
        return () => {
            let pickedCard = Math.floor(Math.random() * 52);
            let pickedSuit = Math.floor(pickedCard / 13);

            return {suit: this.suits[pickedSuit], card: pickedCard % 13};
        }
    }
  }

  let cardPicker = deck.createCardPicker();
  let pickedCard = cardPicker();

  alert("card: " + pickedCard.card + " of " + pickedCard.suit);
```