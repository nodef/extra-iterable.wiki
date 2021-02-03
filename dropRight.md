Discards last n values only. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [drop], [dropRight], [dropWhile], [dropWhileRight].<br>
> Similar: [take], [drop].

<br>

```javascript
iterable.dropRight(x, [n]);
// x: an iterable
// n: number of values (1)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4, 5];
[...iterable.dropRight(x, 2)];
// [ 1, 2, 3 ]

[...iterable.dropRight(x, 3)];
// [ 1, 2 ]
```

<br>
<br>


## References

- [Data.List.drop: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:drop)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

[drop]: https://github.com/nodef/extra-iterable/wiki/drop
[dropWhile]: https://github.com/nodef/extra-iterable/wiki/dropWhile
[take]: https://github.com/nodef/extra-iterable/wiki/take
[:running:]: https://npm.runkit.com/@extra-iterable/drop-right
[:package:]: https://www.npmjs.com/package/@extra-iterable/drop-right
[:moon:]: https://www.npmjs.com/package/@extra-iterable/drop-right.min
[:ledger:]: https://unpkg.com/@extra-iterable/drop-right/
[dropRight]: https://github.com/nodef/extra-iterable/wiki/dropRight
[dropWhileRight]: https://github.com/nodef/extra-iterable/wiki/dropWhileRight
[:vhs:]: https://asciinema.org/a/339737
