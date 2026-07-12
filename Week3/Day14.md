# Day 14 – JavaScript Variables, Data Types and Operators

**Date:** 7 July 2026 (Tuesday)

## 1. Topics Covered

- Variables declared with `const` and `let`
- Strings and numbers
- Boolean values
- The `null` and `undefined` values
- Arithmetic and comparison operators
- Combining values in expressions

## 2. Concepts Learned

A **variable** is a named place to refer to a value in code. JavaScript provides `const` and `let` for declaring variables. Use `const` when the variable will not be reassigned, and `let` when its value needs to change:

```js
const learnerName = "Sam";
let lessonsCompleted = 2;
lessonsCompleted = lessonsCompleted + 1;
```

The value's **data type** describes what kind of information it is. A string is text inside quotes, a number can represent a value used in calculations, and a boolean is either `true` or `false`. `null` is commonly used to represent an intentionally empty value; `undefined` often indicates that a value has not been assigned.

Operators work with values. The `+`, `-`, `*`, and `/` operators perform arithmetic with numbers. When `+` is used with strings, it joins text:

```js
const greeting = "Hello, " + learnerName;
const nextLesson = lessonsCompleted + 1;
```

Comparison operators such as `===` and `>` produce boolean results. For example, `lessonsCompleted > 0` evaluates to `true` when the count is positive. Prefer strict equality (`===`) in beginner examples because it compares without automatically converting different types.

Choosing clear names helps explain what a value represents. JavaScript names are case-sensitive, so `totalPrice` and `totalprice` are different names. A small typo can cause an error or refer to a different variable. Use the console to inspect values as you practice.

## 3. Practical Work

- Declared name, age and favourite topic variables
- Calculated a total from two numbers and printed it
- Joined a greeting string with a name
- Compared two numbers with `===` and `>` and checked the results

## 4. Learning Outcome

I can store values in variables using `const` and `let` and I know strings, numbers and booleans. I also used arithmetic and comparison operators and learned to prefer `===`.

---

[← Back to index](../README.md)
