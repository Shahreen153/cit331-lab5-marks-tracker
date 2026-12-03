## Predictions (Task 1)

| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | (your guess) | 101 |
| C2 | (your guess) | 102 |
| C3 | (your guess) | 1 |
| C4 | (your guess) | true |
| C5 | (your guess) | false |
| Order of D1 to D5 | (your guess) | D1, D2, D3, D5, D4 |

other() started at 1 because each call of makeCounter creates its own private count variable, so it is separate from the one used by nextId().

## Hoisting

Error message: Uncaught ReferenceError: Cannot access 'isPass' before initialization

A function declaration is hoisted, so it can be called before it is written. A function stored in a const (like an arrow function) is not usable until the line that defines it has run.

## this

read returns undefined because an arrow function has no this of its own. It should be written as a short method, read() { return this.label; }, so that this refers to the object.


