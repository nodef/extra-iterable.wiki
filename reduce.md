Reduces values to a single value. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
iterable.reduce(x, fn, [acc]);
// x:   an iterable
// fn:  reduce function (acc, v, i, x)
// acc: initial value
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
[...iterable.reduce(x, (acc, v) => acc+v)];
// 10

[...iterable.reduce(x, (acc, v) => acc+v, 100)];
// 110
```

### references

- [Array.prototype.reduce(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [iterable_reduce: PHP](https://www.php.net/manual/en/function.iterable-reduce.php)
- [Data.List.reduce(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:reduce)

[:running:]: https://npm.runkit.com/@extra-iterable/reduce
[:vhs:]: https://asciinema.org/a/vAxGu2mHltEZaHzzWTpCExH1p
[:package:]: https://www.npmjs.com/package/@extra-iterable/reduce
[:moon:]: https://www.npmjs.com/package/@extra-iterable/reduce.min
