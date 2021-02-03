Discards values from left, while a test passes. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [drop], [dropRight], [dropWhile], [dropWhileRight].<br>
> Similar: [take], [drop].

<br>

```javascript
iterable.dropWhile(x, ft);
// x:  an iterable
// ft: test function (v, i, x)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4, 5];
[...iterable.dropWhile(x, v => v < 3)];
// [ 3, 4, 5 ]

[...iterable.dropWhile(x, v => v < 4)];
// [ 4, 5 ]
```

<br>
<br>


## References

- [Data.List.dropWhile: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:dropWhile)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

[:running:]: https://npm.runkit.com/@extra-iterable/drop-while
[:package:]: https://www.npmjs.com/package/@extra-iterable/drop-while
[:moon:]: https://www.npmjs.com/package/@extra-iterable/drop-while.min
[:ledger:]: https://unpkg.com/@extra-iterable/drop-while/
[drop]: https://github.com/nodef/extra-iterable/wiki/drop
[dropWhile]: https://github.com/nodef/extra-iterable/wiki/dropWhile
[take]: https://github.com/nodef/extra-iterable/wiki/take
[dropRight]: https://github.com/nodef/extra-iterable/wiki/dropRight
[dropWhileRight]: https://github.com/nodef/extra-iterable/wiki/dropWhileRight
[:vhs:]: https://asciinema.org/a/339738
