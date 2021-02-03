Gives values present in both iterables. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [union], [intersection], [difference], [symmetricDifference].

<br>

```javascript
iterable.intersection(x, y, [fc], [fm]);
// x:  an iterable
// y:  another iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```
> :stopwatch: Compare function => O(n²).

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4];
var y = [2, 3, 5];
[...iterable.intersection(x, y)];
// [ 2, 3 ]

var y = [-2, -3, -5];
[...iterable.intersection(x, y, (a, b) => Math.abs(a) - Math.abs(b))];
// [ 2, 3 ]

[...iterable.intersection(x, y, null, v => Math.abs(v))];
// [ 2, 3 ]
```

<br>
<br>


## References

- [Data.Set.intersection: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection: Python](https://www.programiz.com/python-programming/methods/set/intersection)

[:running:]: https://npm.runkit.com/@extra-iterable/intersection
[:package:]: https://www.npmjs.com/package/@extra-iterable/intersection
[:moon:]: https://www.npmjs.com/package/@extra-iterable/intersection.min
[:ledger:]: https://unpkg.com/@extra-iterable/intersection/
[union]: https://github.com/nodef/extra-iterable/wiki/union
[intersection]: https://github.com/nodef/extra-iterable/wiki/intersection
[difference]: https://github.com/nodef/extra-iterable/wiki/difference
[unique]: https://github.com/nodef/extra-iterable/wiki/unique
[isUnique]: https://github.com/nodef/extra-iterable/wiki/isUnique
[isDisjoint]: https://github.com/nodef/extra-iterable/wiki/isDisjoint
[symmetricDifference]: https://github.com/nodef/extra-iterable/wiki/symmetricDifference
[:vhs:]: https://asciinema.org/a/339766
