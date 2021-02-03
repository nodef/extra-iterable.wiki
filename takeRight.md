Keeps last n values only. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [take], [takeRight], [takeWhile], [takeWhileRight].<br>
> Similar: [take], [drop].

<br>

```javascript
iterable.takeRight(x, [n]);
// x: an iterable
// n: number of values (1)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4, 5];
[...iterable.takeRight(x, 2)];
// [ 4, 5 ]

[...iterable.takeRight(x, 3)];
// [ 3, 4, 5 ]
```

<br>
<br>


## References

- [Data.List.take: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:take)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

[take]: https://github.com/nodef/extra-iterable/wiki/take
[takeWhile]: https://github.com/nodef/extra-iterable/wiki/takeWhile
[drop]: https://github.com/nodef/extra-iterable/wiki/drop
[:running:]: https://npm.runkit.com/@extra-iterable/take-right
[:package:]: https://www.npmjs.com/package/@extra-iterable/take-right
[:moon:]: https://www.npmjs.com/package/@extra-iterable/take-right.min
[:ledger:]: https://unpkg.com/@extra-iterable/take-right/
[takeRight]: https://github.com/nodef/extra-iterable/wiki/takeRight
[takeWhileRight]: https://github.com/nodef/extra-iterable/wiki/takeWhileRight
[:vhs:]: https://asciinema.org/a/339836
