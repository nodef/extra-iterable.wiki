Drops values till a test passes. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [take], [takeWhile].<br>
> Similar: [take], [drop].

```javascript
iterable.dropWhile(x, fn, [ths]);
// x:   an iterable
// fn:  test function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...iterable.dropWhile(x, v => v < 3)];
// [ 3, 4, 5 ]

[...iterable.dropWhile(x, v => v < 4)];
// [ 4, 5 ]
```

### references

- [Data.List.dropWhile: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:dropWhile)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

[take]: https://github.com/nodef/extra-iterable/wiki/take
[takeWhile]: https://github.com/nodef/extra-iterable/wiki/takeWhile
[drop]: https://github.com/nodef/extra-iterable/wiki/drop
[:running:]: https://npm.runkit.com/@extra-iterable/drop-while
[:vhs:]: https://asciinema.org/a/329839
[:package:]: https://www.npmjs.com/package/@extra-iterable/drop-while
[:moon:]: https://www.npmjs.com/package/@extra-iterable/drop-while.min
[:ledger:]: https://unpkg.com/@extra-iterable/drop-while/
