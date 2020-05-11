Checks if iterables have no value in common. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.isDisjointOn(x, y, [fn], [ths]);
// x:   an iterable
// y:   another iterable
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.isDisjointOn(x, [2, 5]);
// false

iterable.isDisjointOn(x, [-2, -5]);
// true

iterable.isDisjointOn(x, [-2, -5], v => Math.abs(v));
// false
```

### references

- [Data.Set.disjoint: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:disjoint)
- [Set.isdisjoint: Python](https://www.programiz.com/python-programming/methods/set/isdisjoint)

[compare]: https://github.com/nodef/extra-iterable/wiki/isDisjoint
[map]: https://github.com/nodef/extra-iterable/wiki/isDisjointOn
[:running:]: https://npm.runkit.com/@extra-iterable/is-disjoint-on
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-disjoint-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-disjoint-on.min
[:vhs:]: https://asciinema.org/a/328734
[:ledger:]: https://unpkg.com/@extra-iterable/is-disjoint-on/
