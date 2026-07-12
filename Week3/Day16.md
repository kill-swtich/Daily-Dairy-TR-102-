# Day 16 – Functions, Arrays and Objects

**Date:** 9 July 2026 (Thursday)

## 1. Topics Covered

- Declaring and calling functions
- Parameters and return values
- Arrays as ordered collections
- Accessing array items
- Objects as related key-value data
- Reading object properties

## 2. Concepts Learned

A **function** is a named or reusable block of code that can perform a task. It may receive input through **parameters** and provide a result with `return`:

```js
function add(firstNumber, secondNumber) {
  return firstNumber + secondNumber;
}

const total = add(3, 4);
```

Here, the parameter names describe the inputs, and calling `add` with two values returns their sum. Reusing a function avoids copying the same instructions in several places. A function without a return value can still perform an action, such as printing a message.

An **array** stores an ordered collection of values. Array positions are called indexes and begin at zero:

```js
const topics = ["HTML", "CSS", "JavaScript"];
console.log(topics[0]);
```

The first item is at index `0`, the second at index `1`, and so on. The `length` property gives the number of items. Arrays are useful for lists that a program may display or process.

An **object** groups related information using property names and values:

```js
const learner = {
  name: "Sam",
  level: "beginner"
};
```

The `learner.name` expression reads the `name` property. Objects are useful when several values describe one thing, while arrays are useful when storing an ordered list. An array can also contain objects, such as a list of learners.

## 3. Practical Work

- Wrote a function that returns the product of two numbers
- Made an array of three technologies and printed the second item
- Made an object with a title and duration
- Made an array containing two task objects

## 4. Learning Outcome

I learned how to write functions with parameters and return values. Arrays store ordered lists with indexes starting from 0, and objects store related values with property names.

---

[← Back to index](../README.md)
