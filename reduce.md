Reduces values to a single value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [map], [filter], [reject], [reduce], [accumulate].

<br>

```javascript
iterable.reduce(x, fr, [acc]);
// x:   an iterable
// fr:  reduce function (acc, v, i, x)
// acc: initial value
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4];
iterable.reduce(x, (acc, v) => acc+v);
// 10

iterable.reduce(x, (acc, v) => acc+v, 100);
// 110
```

<br>
<br>


## References

- [Data.List.reduce: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:reduce)
- [Array.prototype.reduce: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [iterable_reduce: PHP](https://www.php.net/manual/en/function.iterable-reduce.php)

[:running:]: https://npm.runkit.com/@extra-iterable/reduce
[:package:]: https://www.npmjs.com/package/@extra-iterable/reduce
[:moon:]: https://www.npmjs.com/package/@extra-iterable/reduce.min
[:ledger:]: https://unpkg.com/@extra-iterable/reduce/
[map]: https://github.com/nodef/extra-iterable/wiki/map
[filter]: https://github.com/nodef/extra-iterable/wiki/filter
[reduce]: https://github.com/nodef/extra-iterable/wiki/reduce
[accumulate]: https://github.com/nodef/extra-iterable/wiki/accumulate
[reject]: https://github.com/nodef/extra-iterable/wiki/reject
[:vhs:]: https://asciinema.org/a/339801
