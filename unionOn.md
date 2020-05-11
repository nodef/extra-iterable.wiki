Gives values present in any iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.unionOn(x, y, [fn], [ths]);
// x:   an iterable
// y:   another iterable
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
var y = [2, 3, 5];
[...iterable.unionOn(x, y)];
// [ 1, 2, 3, 4, 5 ]

var y = [-2, -3, -5];
[...iterable.unionOn(x, y, v => Math.abs(v))];
// [ 1, 2, 3, 4, -5 ]
```

### references

- [Data.Set.union: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:union)
- [_.union: lodash](https://lodash.com/docs/4.17.15#union)
- [Set.union: Python](https://www.programiz.com/python-programming/methods/set/union)

[compare]: https://github.com/nodef/extra-iterable/wiki/union
[map]: https://github.com/nodef/extra-iterable/wiki/unionOn
[:running:]: https://npm.runkit.com/@extra-iterable/union-on
[:package:]: https://www.npmjs.com/package/@extra-iterable/union-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/union-on.min
[:vhs:]: https://asciinema.org/a/328790
[:ledger:]: https://unpkg.com/@extra-iterable/union-on/
