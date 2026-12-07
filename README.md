<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="JavaScript Refresher: a terminal prints output from a script.">
  </picture>
</p>

Nine short parts that revisit core JavaScript, each with a page and a script you can run and change. Written for beginners and for anyone brushing up.

![JavaScript](https://img.shields.io/badge/JavaScript-24220F?logo=javascript&logoColor=F7DF1E)
![Node](https://img.shields.io/badge/Node.js-optional-24220F?logo=nodedotjs&logoColor=6EE7F9)
![Parts](https://img.shields.io/badge/parts-9-24220F?labelColor=24220F&color=F7DF1E)

| Part | Folder | What the script shows |
|---|---|---|
| 1 | `1_Introduction_to_Javascript` | Variables with `let` and `const`, and a loop |
| 2 | `2_Functions_in_Javascript` | Functions and arrow functions |
| 3 | `3_Error_Handling` | `try` and `catch`, and the `ReferenceError` it catches |
| 4 | `4_Objects_And_Modules` | Objects, and `import` and `export` between `script.js` and `greet.js` |
| 5 | `5_ES6_Concepts` | Spread syntax and other ES6 features |
| 6 | `6_Loops_In_Javascript` | `for` and `while` loops |
| 7 | `7_Javascript Arrays` | `map`, `filter` and `reduce` |
| 8 | `8_EventLoop_In_Javascript` | `setTimeout`, `setInterval` and the order output appears in |
| 9 | `9_Promises` | Promises, `catch`, and `await` |

## Run a part

Each folder has an `index.html` that loads `script.js`. Open the page and read the output in the browser's DevTools console. Parts 1, 3, 6 and 8 also run directly with Node:

```bash
git clone https://github.com/Nayeemshaik29/JavaScript.git
cd JavaScript
node 8_EventLoop_In_Javascript/script.js     # prints "Code Starting" and "Code ended" first
```

Part 4 uses ES modules (`type="module"`), so open its `index.html` through a local server such as `npx serve .` rather than from the file system.

```
JavaScript/
├── 1_Introduction_to_Javascript/ … 9_Promises/    index.html + script.js per part
└── 4_Objects_And_Modules/greet.js
```

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
