## Index.js

Each folder should have an `index.js` that will import/require all the files in the folder. For example, if we have the following structure:

```
// Folder
+ constants
    + index.js
    + colors.js
    + placeholder.js

// index.js
module.exports = {
    colors: require('./colors.js')
    placeholder: require('./placeholder.js')
}

// app.js

// Bad
const colorsEnum = require('./constants/colors.js')
const placeholderEnum = require('./constants/placeholder.js')

// Good
const Enums = require('./constants/index.js')

Enums.colors.RED
Enums.placeholder.EMPTY
```

## Enums

All named constants should be uppercase. Define all enums in the constant folders.

```
// colors.js

const BLACK = '#000000'
const RED = '#FF0000'
```

## Resources