Picks an arbitrary prefix.

```javascript
iterable.prefix(x, [n], [r]);
// x: an iterable
// n: number of values (-1 => any)
// r: random seed 0->1
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3];
iterable.prefix(x);
// [1, 2]

iterable.prefix(x, 1);
// [1]

iterable.prefix(x, -1, 0.5);
// [1, 2]
```
