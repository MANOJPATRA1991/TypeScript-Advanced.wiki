```
/**
 * UNDERSTANDING THE THIS KEYWORD
 */

// 'this' is completely dynamic and varies on how we want to invoke a function

// Function
function myFunction() {
    console.log('Function:::', this); -> "this" refers to Window object
}

myFunction();

// Object literal
const myObj = {
    myMethod() {
        console.log('Object:::', this); -> "this" refers to myObj
    }
};

myObj.myMethod();

// Classses
class MyClass {
    myMethod() {
        console.log('Class:::', this); -> "this" refers to MyClass instance
    }
}

const myInstance = new MyClass();
myInstance.myMethod(); // this will refer to MyClass
```