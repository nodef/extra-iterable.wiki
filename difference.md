Gives values not present in another iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [union], [intersection], [difference], [symmetricDifference].

<br>

```javascript
iterable.difference(x, y, [fc], [fm]);
// x:  an iterable
// y:  another iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```
> :stopwatch: Compare function => O(n²).

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4, 5];
var y = [2, 4];
[...iterable.difference(x, y)];
// [ 1, 3, 5 ]

var y = [-2, -4];
[...iterable.difference(x, y)];
// [ 1, 2, 3, 4, 5 ]

[...iterable.difference(x, y, (a, b) => Math.abs(a) - Math.abs(b))];
// [ 1, 3, 5 ]

[...iterable.difference(x, y, null, v => Math.abs(v))];
// [ 1, 3, 5 ]
```

<br>
<br>


## References

- [Data.List.\\: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference: Python](https://www.programiz.com/python-programming/methods/set/difference)

[:running:]: https://npm.runkit.com/@extra-iterable/difference
[:package:]: https://www.npmjs.com/package/@extra-iterable/difference
[:moon:]: https://www.npmjs.com/package/@extra-iterable/difference.min
[:ledger:]: https://unpkg.com/@extra-iterable/difference/
[union]: https://github.com/nodef/extra-iterable/wiki/union
[intersection]: https://github.com/nodef/extra-iterable/wiki/intersection
[difference]: https://github.com/nodef/extra-iterable/wiki/difference
[unique]: https://github.com/nodef/extra-iterable/wiki/unique
[isUnique]: https://github.com/nodef/extra-iterable/wiki/isUnique
[isDisjoint]: https://github.com/nodef/extra-iterable/wiki/isDisjoint
[symmetricDifference]: https://github.com/nodef/extra-iterable/wiki/symmetricDifference
[:vhs:]: https://asciinema.org/a/339735
