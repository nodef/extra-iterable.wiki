Picks an arbitrary suffix.

```javascript
array.suffix(x, [n], [r]);
// x: an array
// n: number of values (-1 => any)
// r: random seed 0->1
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.suffix(x);
// [2, 3]

array.suffix(x, 1);
// [3]

array.suffix(x, -1, 0.5);
// [2, 3]
```
