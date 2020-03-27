Picks an arbitrary prefix.

```javascript
array.prefix(x, [n], [r]);
// x: an array
// n: number of values (-1 => any)
// r: random seed 0->1
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.prefix(x);
// [1, 2]

array.prefix(x, 1);
// [1]

array.prefix(x, -1, 0.5);
// [1, 2]
```
