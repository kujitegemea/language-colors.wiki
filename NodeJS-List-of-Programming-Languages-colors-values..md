## Installation

Using npm:

```bash
npm install language-colors
```

Using bower:

```bash
bower install language-colors
```

Using yarn:

```bash
yarn add language-colors
```

## Usage

All the colors are exported in lowercase and some invalid characters is changed to conform with JavaScript identifier naming rules. The colors are exported as the [color](https://github.com/Qix-/color) objects.

```js
const LanguageColors = require("language-colors")

console.log(LanguageColors.c); //ANSI C
console.log(LanguageColors.cpp); //C++
```
