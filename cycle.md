Gives values that cycle through an iterable. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
iterable.cycle(x, [n]);
// x: an iterable
// n: number of values (-1 => Inf)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3];
[...iterable.cycle(x, 2)];
// [ 1, 2 ]

[...iterable.cycle(x, 4)];
// [ 1, 2, 3, 1 ]

[...iterable.cycle(x, 6)];
// [ 1, 2, 3, 1, 2, 3 ]
```

### references

- [List-Extra.cycle: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#cycle)
- [Data.List.cycle: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:cycle)

[:running:]: https://npm.runkit.com/@extra-iterable/cycle
[:vhs:]: https://asciinema.org/a/mjbaL3nJW30DI7bq4wkCUYArL
[:package:]: https://www.npmjs.com/package/@extra-iterable/cycle
[:moon:]: https://www.npmjs.com/package/@extra-iterable/cycle.min
