* Simple Example
```typescript
  class Greeter {
    greeting: string;
    constructor(message: string) {
        this.greeting = message; // this.. This denotes that it’s a member access.
    }
    greet() {
        return "Hello, " + this.greeting;
    }
  }

  let greeter = new Greeter("world"); // new calls into the constructor we defined earlier
```  
  
* Inheritance
```typescript
  class Animal {
    move(distanceInMeters: number = 0) {
        console.log(`Animal moved ${distanceInMeters}m.`);
    }
  }
  class Dog extends Animal {
    bark() {
        console.log('Woof! Woof!');
    }
  }
  const dog = new Dog();
  dog.bark();
  dog.move(10);
  dog.bark();
```
```typescript
  class Animal {
    name: string;
    constructor(theName: string) { this.name = theName; }
    move(distanceInMeters: number = 0) {
        console.log(`${this.name} moved ${distanceInMeters}m.`);
    }
  }
  class Snake extends Animal {
    constructor(name: string) { 
      super(name); // execute the constructor of the base class
    }
    move(distanceInMeters = 5) {
        console.log("Slithering...");
        super.move(distanceInMeters);
    }
  }
  class Horse extends Animal {
    constructor(name: string) { 
      super(name); // execute the constructor of the base class
    }
    move(distanceInMeters = 45) {
        console.log("Galloping...");
        super.move(distanceInMeters);
    }
  }

  let sam = new Snake("Sammy the Python");
  let tom: Animal = new Horse("Tommy the Palomino");
  sam.move();
  tom.move(34);
  /* Output:
     Slithering...
     Sammy the Python moved 5m.
     Galloping...
     Tommy the Palomino moved 34m.
  */
```  
  
* Public, Private, and Protected Modifiers
  * When a member is marked private, it cannot be accessed from outside of its containing class
```typescript
  class Animal {
    private name: string;
    constructor(theName: string) { this.name = theName; }
  }
  new Animal("Cat").name; // Error: 'name' is private;
```
  * TypeScript is a structural type system. When we compare two different types, regardless of where they came from, if the types of all members are compatible, then we say the types themselves are compatible. However, when comparing types that have private and protected members, we treat these types differently.
```typescript
  class Animal {
    private name: string;
    constructor(theName: string) { this.name = theName; }
  }

  class Rhino extends Animal {
    constructor() { super("Rhino"); }
  }

  class Employee {
    private name: string;
    constructor(theName: string) { this.name = theName; }
  }

  let animal = new Animal("Goat");
  let rhino = new Rhino();
  let employee = new Employee("Bob");

  animal = rhino;
  animal = employee; // Error: 'Animal' and 'Employee' are not compatible
```  
  * Understanding protected
    * Like the private modifier with the exception that members declared protected can also be accessed by instances of deriving classes
```typescript
  class Person {
    protected name: string;
    constructor(name: string) { this.name = name; }
  }

  class Employee extends Person {
    private department: string;
    constructor(name: string, department: string) {
        super(name);
        this.department = department;
    }
    public getElevatorPitch() {
        return `Hello, my name is ${this.name} and I work in ${this.department}.`;
    }
  }

  let howard = new Employee("Howard", "Sales");
  console.log(howard.getElevatorPitch());
  console.log(howard.name); // error
```
```typescript
  class Person {
    protected name: string;
    protected constructor(theName: string) { this.name = theName; }
  }
  // Employee can extend Person
  class Employee extends Person {
    private department: string;
    constructor(name: string, department: string) {
        super(name);
        this.department = department;
    }
    public getElevatorPitch() {
        return `Hello, my name is ${this.name} and I work in ${this.department}.`;
    }
  }

  let howard = new Employee("Howard", "Sales");
  let john = new Person("John"); // Error: The 'Person' constructor is protected
```
  
* Readonly modifier
* Accessors
* Static Properties
* Abstract Classes
* Advanced Techniques
  * Constructor functions
  * Using a class as an interface