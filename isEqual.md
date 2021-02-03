Checks if two iterables are equal. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [compare], [isEqual].

<br>

```javascript
iterable.isEqual(x, y, [fc], [fm]);
// x:  an iterable
// y:  another iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2];
iterable.isEqual(x, [1, 2]);
// true

iterable.isEqual(x, [11, 12]);
// false

iterable.isEqual(x, [11, 12], (a, b) => (a % 10) - (b % 10));
// true

iterable.isEqual(x, [11, 12], null, v => v % 10);
// true
```

<br>
<br>


## References

- [is-iterables-equal: @teaegg](https://www.npmjs.com/package/is-iterables-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)

[:running:]: https://npm.runkit.com/@extra-iterable/is-equal
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-equal
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-equal.min
[:ledger:]: https://unpkg.com/@extra-iterable/is-equal/
[compare]: https://github.com/nodef/extra-iterable/wiki/compare
[isEqual]: https://github.com/nodef/extra-iterable/wiki/isEqual
[:vhs:]: https://asciinema.org/a/339771
