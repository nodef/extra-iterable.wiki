Checks if two iterables are equal. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
iterable.isEqual(x, y, [fn]);
// x:  an iterable
// y:  another iterable
// fn: compare function (a, b)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2];
iterable.isEqual(x, [1, 2]);
// true

iterable.isEqual(x, [11, 12]);
// false

iterable.isEqual(x, [11, 12], (a, b) => (a % 10) - (b % 10));
// true
```

### references

- [is-iterables-equal: @teaegg](https://www.npmjs.com/package/is-iterables-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)

[:running:]: https://npm.runkit.com/@extra-iterable/is-equal
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-equal
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-equal.min
[:vhs:]: https://asciinema.org/a/328735
[:ledger:]: https://unpkg.com/@extra-iterable/is-equal/
