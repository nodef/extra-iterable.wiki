Gives values not present in both iterables. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [union], [intersection], [difference], [symmetricDifference].

<br>

```javascript
iterable.symmetricDifference(x, y, [fc], [fm]);
// x:  an iterable
// y:  another iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```
> :stopwatch: Compare function => O(n²).

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4];
var y = [3, 4, 5];
[...iterable.symmetricDifference(x, y)];
// [ 1, 2, 5 ]

var y = [-3, -4, -5];
[...iterable.symmetricDifference(x, y)];
// [
//    1,  2,  3, 4,
//   -3, -4, -5
// ]

[...iterable.symmetricDifference(x, y, (a, b) => Math.abs(a) - Math.abs(b))];
// [ 1, 2, -5 ]

[...iterable.symmetricDifference(x, y, null, v => Math.abs(v))];
// [ 1, 2, -5 ]
```

<br>
<br>


## References

- [Data.List.\\: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference: Python](https://www.programiz.com/python-programming/methods/set/difference)

[union]: https://github.com/nodef/extra-iterable/wiki/union
[intersection]: https://github.com/nodef/extra-iterable/wiki/intersection
[difference]: https://github.com/nodef/extra-iterable/wiki/difference
[unique]: https://github.com/nodef/extra-iterable/wiki/unique
[isUnique]: https://github.com/nodef/extra-iterable/wiki/isUnique
[isDisjoint]: https://github.com/nodef/extra-iterable/wiki/isDisjoint
[:running:]: https://npm.runkit.com/@extra-iterable/symmetric-difference
[:package:]: https://www.npmjs.com/package/@extra-iterable/symmetric-difference
[:moon:]: https://www.npmjs.com/package/@extra-iterable/symmetric-difference.min
[:ledger:]: https://unpkg.com/@extra-iterable/symmetric-difference/
[symmetricDifference]: https://github.com/nodef/extra-iterable/wiki/symmetricDifference
[:vhs:]: https://asciinema.org/a/339833
