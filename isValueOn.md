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
iterable.isValueOn(x, 3);
// false

iterable.isValueOn(x, 3, v => Math.abs(a));
// true
```
