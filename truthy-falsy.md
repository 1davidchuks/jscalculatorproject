# JavaScript Truthy and Falsy Values

## Falsy Values
- `false`
- `0`
- `""` (empty string)
- `null`
- `undefined`
- `NaN`

## Truthy Values
- Non-zero numbers
- Non-empty strings
- Objects and arrays
- `true`

## Example
```js
if ("hello") {
  console.log("Truthy!"); // This will run
}

if (0) {
  console.log("Falsy!"); // This won't run
}

---

## 🌳 Step 6: Export DOM Tree Diagram

Use [draw.io](https://draw.io) or [Lucidchart](https://lucidchart.com) to create a DOM tree for the “Guess My Number” game. Save it as:

> ✅ `guess-my-number-dom.png`

Place it in the same folder.

---

## 📄 Step 7: Create README File

### 🔹 File: `README.md`

```markdown
# JavaScript Calculator Project

## Contents
- `index.html`: Calculator UI
- `script.js`: Calculator logic
- `built-in-objects.md`: Notes on JS built-in objects
- `truthy-falsy.md`: Notes on truthy/falsy values
- `guess-my-number-dom.png`: DOM tree diagram

## Hosted on GitHub Pages
[Click here to view](https://yourusername.github.io/js-calculator-project/)
