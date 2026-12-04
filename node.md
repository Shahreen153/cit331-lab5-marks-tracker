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

## Objects and JSON (Task 2)

1. G2 used spread, which makes a real copy. G3 only made a second name for the same object, so changing it changed the original.
2. F2 is undefined because an arrow function has no this of its own. Fix: write read() { return this.label; } as a short method.
3. ?? is better than || when 0 or an empty string is a valid value, because ?? only replaces null and undefined.
4. SyntaxError.
5. localStorage can only keep text. JSON.stringify turns an object into text to save, and JSON.parse turns the text back into an object.

## Sorting

Without the copy, sort() rearranged the real records array, so changing the view changed the data. Sorting a copy [...records] keeps the original order safe.

## Validation

Without the ^ and $ anchors, the regular expression matches any text that merely contains a valid course code, so 123CIT331 was accepted. The anchors force the whole value to match the pattern.

## Storage and security

1. The hostile record did not appear because loadRecords checks every stored item with isValidRecord, and the bad course name failed the course rule.
2. Two defences protected the page: validating data on load, and using textContent (not innerHTML) so text is never run as HTML.
3. Client-side validation alone is never enough because users can edit localStorage, change the page in DevTools or send requests directly, so a server must validate again.

## Bug log (Task 7)

| # | Symptom (what I saw) | Cause | Fix |
|---|----------------------|-------|-----|
| 1 | double(4) returned undefined | Arrow function had braces but no return | const double = (n) => n * 2; |
| 2 | Sorted as [1,10,100,9] | sort() without a compare function sorts as text | .sort((a, b) => a - b) |
| 3 | isPass(50) returned false | > excludes exactly 50 | percentage >= 50 |
| 4 | total returned NaN (null in JSON) | <= reads one item past the end | i < numbers.length |
| 5 | average([]) threw an error | reduce on an empty array with no start value throws | Return 0 for empty array and use reduce(..., 0) |
| 6 | removeId kept and changed every item | = assigns instead of comparing | item.id !== id |
| 7 | cheapNames returned undefined | forEach returns undefined, not a new array | Use map after filter |
| 8 | Original record changed | const copy = record is the same object, not a copy | return { ...record, obtained: marks }; |
| 9 | parseOrEmpty("not json") crashed | JSON.parse throws on invalid text | Wrap in try/catch and return [] |
| 10 | CIT3315 was accepted | Regex had no ^ and $ anchors | /^[A-Z]{3}\d{3}$/ |