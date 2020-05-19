Checks if iterables have no value in common. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [union], [intersection], [difference], [unique], [isUnique], [isDisjoint].

```javascript
iterable.isDisjoint(x, y, [fc], [fm]);
// x:  an iterable
// y:  another iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```
> :stopwatch: Compare function => O(n²).

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.isDisjoint(x, [2, 5]);
// false

iterable.isDisjoint(x, [-2, -5]);
// true

iterable.isDisjoint(x, [-2, -5], (a, b) => Math.abs(a) - Math.abs(b));
// false

iterable.isDisjoint(x, [-2, -5], null, v => Math.abs(v));
// false
```

### references

- [Data.Set.disjoint: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:disjoint)
- [Set.isdisjoint: Python](https://www.programiz.com/python-programming/methods/set/isdisjoint)

[:running:]: https://npm.runkit.com/@extra-iterable/is-disjoint
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-disjoint
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-disjoint.min
[:ledger:]: https://unpkg.com/@extra-iterable/is-disjoint/
[union]: https://github.com/nodef/extra-iterable/wiki/union
[intersection]: https://github.com/nodef/extra-iterable/wiki/intersection
[difference]: https://github.com/nodef/extra-iterable/wiki/difference
[unique]: https://github.com/nodef/extra-iterable/wiki/unique
[isUnique]: https://github.com/nodef/extra-iterable/wiki/isUnique
[isDisjoint]: https://github.com/nodef/extra-iterable/wiki/isDisjoint
[:vhs:]: https://asciinema.org/a/331957
