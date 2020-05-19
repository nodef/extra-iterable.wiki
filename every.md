Checks if all values satisfy a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [some], [every].

```javascript
iterable.every(x, [fn], [ths]);
// x:   an iterable
// fn:  test function (v, i ,x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3, -4];
iterable.every(x, v => v > 0);
// false

iterable.every(x, v => v > -10);
// true
```

### references

- [Array.prototype.every: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every)
- [all: Python](https://docs.python.org/3/library/functions.html#all)

[some]: https://github.com/nodef/extra-iterable/wiki/some
[every]: https://github.com/nodef/extra-iterable/wiki/every
[:running:]: https://npm.runkit.com/@extra-iterable/every
[:package:]: https://www.npmjs.com/package/@extra-iterable/every
[:moon:]: https://www.npmjs.com/package/@extra-iterable/every.min
[:ledger:]: https://unpkg.com/@extra-iterable/every/
[:vhs:]: https://asciinema.org/a/331928
