Picks an arbitrary infix.

```javascript
array.infix(x, [n], [r]);
// x: an array
// n: number of values (-1 => any)
// r: random seed 0->1
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.infix(x);
// [1, 2]

array.infix(x, 1);
// [2]

array.infix(x, 1, 0.5);
// [2]
```
