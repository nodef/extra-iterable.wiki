Keeps the values which pass a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [map], [filter], [reduce], [accumulate].

```javascript
iterable.filter(x, fn, [ths]);
// x:   an iterable
// fn:  test function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...iterable.filter(x, v => v % 2 === 1)];
// [ 1, 3, 5 ]

[...iterable.filter(x, v => v % 2 === 0)];
// [ 2, 4 ]
```

### references

- [Data.List.filter: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:filter)
- [Array.prototype.filter: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [iterable_filter: PHP](https://www.php.net/manual/en/function.iterable-filter.php)

[:running:]: https://npm.runkit.com/@extra-iterable/filter
[:package:]: https://www.npmjs.com/package/@extra-iterable/filter
[:moon:]: https://www.npmjs.com/package/@extra-iterable/filter.min
[:ledger:]: https://unpkg.com/@extra-iterable/filter/
[:vhs:]: https://asciinema.org/a/331145
[map]: https://github.com/nodef/extra-iterable/wiki/map
[filter]: https://github.com/nodef/extra-iterable/wiki/filter
[reduce]: https://github.com/nodef/extra-iterable/wiki/reduce
[accumulate]: https://github.com/nodef/extra-iterable/wiki/accumulate
