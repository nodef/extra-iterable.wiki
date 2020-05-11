Gives values of an iterable not present in another. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.differenceOn(x, y, [fn], [ths]);
// x:   an iterable
// y:   another iterable
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
var y = [2, 4];
[...iterable.differenceOn(x, y)];
// [ 1, 3, 5 ]

var y = [-2, -4];
[...iterable.differenceOn(x, y)];
// [ 1, 2, 3, 4, 5 ]

[...iterable.differenceOn(x, y, v => Math.abs(v))];
// [ 1, 3, 5 ]
```

### references

- [Data.List.\\: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference: Python](https://www.programiz.com/python-programming/methods/set/difference)

[compare]: https://github.com/nodef/extra-iterable/wiki/difference
[map]: https://github.com/nodef/extra-iterable/wiki/differenceOn
[:running:]: https://npm.runkit.com/@extra-iterable/difference-on
[:package:]: https://www.npmjs.com/package/@extra-iterable/difference-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/difference-on.min
[:vhs:]: https://asciinema.org/a/328708
[:ledger:]: https://unpkg.com/@extra-iterable/difference-on/
