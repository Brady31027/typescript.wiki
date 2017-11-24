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
  * Readonly properties must be initialized at their declaration or in the constructor
```typescript
  class Octopus {
    readonly name: string;
    readonly numberOfLegs: number = 8;
    constructor (theName: string) {
        this.name = theName;
    }
  }
  let dad = new Octopus("Man with the 8 strong legs");
  dad.name = "Man with the 3-piece suit"; // error! name is readonly.
```
```typescript
  class Octopus {
    readonly numberOfLegs: number = 8;
    constructor(readonly name: string) {
    }
  }
```
* Accessors
  * TypeScript supports getters/setters as a way of intercepting accesses to a member of an object
  * Accessors with a get and no set are automatically inferred to be readonly
    * Without Setter/Getter
```typescript
  class Employee {
    fullName: string;
  }
  let employee = new Employee();
  employee.fullName = "Bob Smith";
  if (employee.fullName) {
    console.log(employee.fullName);
  }
```
    * With Setter/Getter
```typescript
  let passcode = "secret passcode";

  class Employee {
    private _fullName: string;

    get fullName(): string {
        return this._fullName;
    }

    set fullName(newName: string) {
        if (passcode && passcode == "secret passcode") {
            this._fullName = newName;
        }
        else {
            console.log("Error: Unauthorized update of employee!");
        }
    }
  }

  let employee = new Employee();
  employee.fullName = "Bob Smith";
  if (employee.fullName) {
    console.log(employee.fullName);
  }
```
* Static Properties
  *  Visible on the class itself rather than on the instances
```typescript
  class Grid {
    static origin = {x: 0, y: 0};
    calculateDistanceFromOrigin(point: {x: number; y: number;}) {
        let xDist = (point.x - Grid.origin.x);
        let yDist = (point.y - Grid.origin.y);
        return Math.sqrt(xDist * xDist + yDist * yDist) / this.scale;
    }
    constructor (public scale: number) { }
  }

  let grid1 = new Grid(1.0);  // 1x scale
  let grid2 = new Grid(5.0);  // 5x scale

  console.log(grid1.calculateDistanceFromOrigin({x: 10, y: 10}));
  console.log(grid2.calculateDistanceFromOrigin({x: 10, y: 10}));
```
* Abstract Classes
```typescript
  abstract class Department {
    constructor(public name: string) { }
    printName(): void {
        console.log("Department name: " + this.name);
    }
    abstract printMeeting(): void; // must be implemented in derived classes
  }
  class AccountingDepartment extends Department {
    constructor() {
        super("Accounting and Auditing"); // constructors in derived classes must call super()
    }
    printMeeting(): void {
        console.log("The Accounting Department meets each Monday at 10am.");
    }
    generateReports(): void {
        console.log("Generating accounting reports...");
    }
  }

  let department: Department; // ok to create a reference to an abstract type
  department = new Department(); // error: cannot create an instance of an abstract class
  department = new AccountingDepartment(); // ok to create and assign a non-abstract subclass
  department.printName();
  department.printMeeting();
  department.generateReports(); // error: method doesn't exist on declared abstract type
```
* Advanced Techniques
  * Using a class as an interface
```typescript
  class Point {
    x: number;
    y: number;
  }

  interface Point3d extends Point {
    z: number;
  }

  let point3d: Point3d = {x: 1, y: 2, z: 3};
```