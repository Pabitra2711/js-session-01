1. VAR
- A variable declared using var can be declared again and its value can also be changed.
- It follows Global Scope and Function Scope.
- Example:
var student = "Sam";
var student = "Pabi";
console.log(student);


2. LET
- A variable declared using let can be assigned a new value, but it cannot be declared again within the same scope.
- It follows Block Scope and is also limited by Function Scope.
- Example:
let a = 10;
a = 20;
console.log(a);


3. CONST
- A variable declared using const must be given a value at the time of declaration.
- Its value cannot be reassigned, and it cannot be declared again within the same scope.
- It follows Block Scope and is also limited by Function Scope.
- Example:
const a = true;
console.log(a);
