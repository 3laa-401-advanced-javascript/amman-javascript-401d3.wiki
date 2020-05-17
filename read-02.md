Name 3 advantages to Test Driven Development
1-You receive fast feedback
2-TDD creates a detailed specification
3-TDD reduces the time spent on rework.

in what case would you need to use beforeEach() or afterEach() in a test suite?
The BeforeEach and AfterEach commands allow you to define setup and teardown tasks that are performed at the beginning and end of every It block. This can eliminate duplication of code in test scripts, BeforeEach blocks in the Describe scope are executed first, followed by BeforeEach blocks in the Context scope. after each blocks are the reverse of this, with the Context AfterEach blocks executing before Describe

what is one downside of Test Driven Development?
in TDD properly you will have to fail a lot before you succeed

What’s the primary difference between ES6 Classes and Constructor/Prototype Classes?
class defines a type which can be instantiated at runtime, whereas a prototype is itself an object instance

Name a use case for a static method?
when you want to provide class level access to a method
Write an example of a Higher Order function and describe the use case it solves?

function sayhello(preson)
{
    return function(){
        console.log('hey',preson);
    }
}
create smaller functions that only take care of one piece of logic
terms:
functional programming: is the process of building software by composing pure functions
pure function: are functions that accept an input and returns a value without modifying any data outside its scope
higher-order function: is a function that can take another function as an argument, or that returns a function as a result.
Immutable state: is a state that cannot be changed
object: object is a standalone entity, with properties and type


Object-Oriented Programming (OOP) refers to using self-contained pieces of code to develop application

class: is an extensible program-code-template for creating objects, providing initial values for state (member variables) and implementations of behavior (member functions or methods)

prototype: is an object that is associated with every functions and objects by default in JavaScript

instance reference to an object created by new or the equivalent.

Context:  is related to objects. It refers to the object within the function being executed
this: keyword refers to the object it belongs to.
Test-driven development (TDD) is a development technique where you must first write a test that fails before you write new functional code
Jest: can be used to test any JavaScript library
unit -test:a level of software testing where individual units, components of a software are tested. The purpose is to validate that each unit of the software performs as designed.