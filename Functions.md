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
* this Parameters
```typescript
  function f(this: void) {
    // make sure `this` is unusable in this standalone function
  }
```
```typescript
  interface Card {
    suit: string;
    card: number;
  }
  interface Deck {
    suits: string[];
    cards: number[];
    createCardPicker(this: Deck): () => Card;
  }
  let deck: Deck = {
    suits: ["hearts", "spades", "clubs", "diamonds"],
    cards: Array(52),
    // NOTE: The function now explicitly specifies that its callee must be of type Deck
    // TypeScript knows that createCardPicker expects to be called on a Deck object
    // That means that this is of type Deck now, not any
    createCardPicker: function(this: Deck) {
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
* this Parameters in Callbacks
  * You can also run into errors with this in callbacks
    * When you pass functions to a library that will later call them
    * Because the library that calls your callback will call it like a normal function
      * "this" will be undefined
  * To fix the above error
    * The library author needs to annotate the callback type with "this"
    * Annotate your calling code with "this"
```typescript
  interface UIElement {
    // library author needs to annotate the callback type with "this"
    // this: void means that addClickListener expects onclick to be a function that does not require a this type
    addClickListener(onclick: (this: void, e: Event) => void): void;
  }
```
```typescript
  // Annotate your calling code with "this"
  class Handler {
    info: string;
    onClickBad(this: Handler, e: Event) {
        // Oops, used this here. using this callback would crash at runtime
        // We make it explicit that onClickBad must be called on an instance of Handler
        // Then TypeScript will detect that addClickListener requires a function that has this: void
        this.info = e.message;
    }
  }
  let h = new Handler();
  uiElement.addClickListener(h.onClickBad); // error!
```  
```typescript
  class Handler {
    info: string;
    onClickGood(this: void, e: Event) {
        // can't use this here because it's of type void!
        console.log('clicked!');
    }
  }
  let h = new Handler();
  uiElement.addClickListener(h.onClickGood);
```
```typescript
  class Handler {
    info: string;
    // if we want to use "this" for Handler, we have to use arrow function
    // because arrow function doesn't capture "this"
    onClickGood = (e: Event) => { this.info = e.message }
  }
```
* Overloads
```typescript
  let suits = ["hearts", "spades", "clubs", "diamonds"];

  function pickCard(x): any {
    // Check to see if we're working with an object/array
    // if so, they gave us the deck and we'll pick the card
    if (typeof x == "object") {
        let pickedCard = Math.floor(Math.random() * x.length);
        return pickedCard;
    }
    // Otherwise just let them pick the card
    else if (typeof x == "number") {
        let pickedSuit = Math.floor(x / 13);
        return { suit: suits[pickedSuit], card: x % 13 };
    }
  }

  let myDeck = [{ suit: "diamonds", card: 2 }, { suit: "spades", card: 10 }, { suit: "hearts", card: 4 }];
  let pickedCard1 = myDeck[pickCard(myDeck)];
  alert("card: " + pickedCard1.card + " of " + pickedCard1.suit);

  let pickedCard2 = pickCard(15);
  alert("card: " + pickedCard2.card + " of " + pickedCard2.suit);
```
```typescript
  let suits = ["hearts", "spades", "clubs", "diamonds"];

  function pickCard(x: {suit: string; card: number; }[]): number;
  function pickCard(x: number): {suit: string; card: number; };
  function pickCard(x): any {
    // Check to see if we're working with an object/array
    // if so, they gave us the deck and we'll pick the card
    if (typeof x == "object") {
        let pickedCard = Math.floor(Math.random() * x.length);
        return pickedCard;
    }
    // Otherwise just let them pick the card
    else if (typeof x == "number") {
        let pickedSuit = Math.floor(x / 13);
        return { suit: suits[pickedSuit], card: x % 13 };
    }
  }

  let myDeck = [{ suit: "diamonds", card: 2 }, { suit: "spades", card: 10 }, { suit: "hearts", card: 4 }];
  let pickedCard1 = myDeck[pickCard(myDeck)];
  alert("card: " + pickedCard1.card + " of " + pickedCard1.suit);

  let pickedCard2 = pickCard(15);
  alert("card: " + pickedCard2.card + " of " + pickedCard2.suit);
```