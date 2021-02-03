Gives values present in any iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [union], [intersection], [difference], [symmetricDifference].

<br>

```javascript
iterable.union(x, y, [fc], [fm]);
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
[...iterable.union(x, y)];
// [ 1, 2, 3, 4, 5 ]

var y = [-3, -4, -5];
[...iterable.union(x, y)];
// [
//    1,  2,  3, 4,
//   -3, -4, -5
// ]

[...iterable.union(x, y, (a, b) => Math.abs(a) - Math.abs(b))];
// [ 1, 2, 3, 4, -5 ]

[...iterable.union(x, y, null, v => Math.abs(v))];
// [ 1, 2, 3, 4, -5 ]
```

<br>
<br>


## References

- [Data.Set.union: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:union)
- [_.union: lodash](https://lodash.com/docs/4.17.15#union)
- [Set.union: Python](https://www.programiz.com/python-programming/methods/set/union)

[:running:]: https://npm.runkit.com/@extra-iterable/union
[:package:]: https://www.npmjs.com/package/@extra-iterable/union
[:moon:]: https://www.npmjs.com/package/@extra-iterable/union.min
[:ledger:]: https://unpkg.com/@extra-iterable/union/
[union]: https://github.com/nodef/extra-iterable/wiki/union
[intersection]: https://github.com/nodef/extra-iterable/wiki/intersection
[difference]: https://github.com/nodef/extra-iterable/wiki/difference
[unique]: https://github.com/nodef/extra-iterable/wiki/unique
[isUnique]: https://github.com/nodef/extra-iterable/wiki/isUnique
[isDisjoint]: https://github.com/nodef/extra-iterable/wiki/isDisjoint
[symmetricDifference]: https://github.com/nodef/extra-iterable/wiki/symmetricDifference
[:vhs:]: https://asciinema.org/a/339839
