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
iterable.includes(x, 3);
// false

iterable.includes(x, -3);
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
