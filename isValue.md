Gets part of an iterable. [:running:] [:vhs:] [:package:] [:moon:]
> Similar: [keys], [values], [entries].

```javascript
iterable.slice(x, [i], [I]);
// x: an iterable
// i: start index (0)
// I: end index (end)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3];
iterable.isValue(x, 3);
// false

iterable.isValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// true
```
