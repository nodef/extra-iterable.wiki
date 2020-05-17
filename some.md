Checks if any value satisfies a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [some], [every].

```javascript
iterable.some(x, [fn], [ths]);
// x:   an iterable
// fn:  test function (v, i ,x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3, -4];
iterable.some(x, v => v > 10);
// false

iterable.some(x, v => v < 0);
// true
```

### references

- [Array.prototype.some: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some)
- [any: Python](https://docs.python.org/3/library/functions.html#any)

[some]: https://github.com/nodef/extra-iterable/wiki/some
[every]: https://github.com/nodef/extra-iterable/wiki/every
[:running:]: https://npm.runkit.com/@extra-iterable/some
[:package:]: https://www.npmjs.com/package/@extra-iterable/some
[:moon:]: https://www.npmjs.com/package/@extra-iterable/some.min
[:vhs:]: https://asciinema.org/a/328783
[:ledger:]: https://unpkg.com/@extra-iterable/some/
