# Merge Discontinuous Time Ranges

This small Node.js module merges time ranges that either overlap or are separated by very small gaps.  
If the gap between two time ranges is smaller than a given threshold (in milliseconds), they are treated as continuous and merged into a single range.

---

## How to Run

1. Make sure Node.js is installed on your system.
2. Open the terminal in this folder.
3. Run the command below:

```bash
node test.js

---
## Examples

### Example 1
```js
const { mergeTimeRanges } = require('./mergeTimeRanges');

const ranges = [
  [1000, 2000],
  [2500, 4000],
  [3900, 4100],
  [8000, 9000],
  [9050, 9500]
];

const threshold = 200;

console.log(mergeTimeRanges(ranges, threshold));
```

**Expected Output:**
```
[ [1000, 2000], [2500, 4100], [8000, 9500] ]
```

---

### Example 2
```js
const { mergeTimeRanges } = require('./mergeTimeRanges');

const ranges = [
  [0, 10],
  [15, 20],
  [25, 30]
];

const threshold = 4;

console.log(mergeTimeRanges(ranges, threshold));
```

**Expected Output:**
```
[ [0, 10], [15, 20], [25, 30] ]
```

---

### Example 3
```js
const { mergeTimeRanges } = require('./mergeTimeRanges');

const ranges = [
  [0, 10],
  [12, 15],
  [17, 25],
  [27, 35]
];

const threshold = 3;

console.log(mergeTimeRanges(ranges, threshold));
```

**Expected Output:**
```
[ [0, 35] ]
```