Picks an arbitrary suffix.

```javascript
iterable.suffix(x, [n], [r]);
// x: an iterable
// n: number of values (-1 => any)
// r: random seed 0->1
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3];
iterable.suffix(x);
// [2, 3]

iterable.suffix(x, 1);
// [3]

iterable.suffix(x, -1, 0.5);
// [2, 3]
```
