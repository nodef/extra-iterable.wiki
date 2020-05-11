Calls a function for each value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
iterable.forEach(x, fn, [ths]);
// x:   an iterable
// fn:  called function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3, -4];
iterable.forEach(x, v => console.log(v));
// 1
// 2
// -3
// -4
```

### references

- [Array.prototype.forEach: MDN web docs](hhttps://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
- [array_walk: PHP](https://www.php.net/manual/en/function.array-walk.php)

[some]: https://github.com/nodef/extra-iterable/wiki/some
[every]: https://github.com/nodef/extra-iterable/wiki/every
[:running:]: https://npm.runkit.com/@extra-iterable/for-each
[:package:]: https://www.npmjs.com/package/@extra-iterable/for-each
[:moon:]: https://www.npmjs.com/package/@extra-iterable/for-each.min
[:vhs:]: https://asciinema.org/a/328719
[:ledger:]: https://unpkg.com/@extra-iterable/for-each/
