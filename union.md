Gives values present in any iterable. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [compare], [map].

```javascript
iterable.union(x, y, [fn]);
// x:  an iterable
// y:  another iterable
// fn: compare function (a, b)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
var y = [2, 3, 5];
[...iterable.union(x, y)];
// [1, 2, 3, 4, 5]

var y = [-2, -3, -5];
[...iterable.union(x, y, (a, b) => Math.abs(a) - Math.abs(b))];
// [1, 2, 3, 4, -5]
```

### references

- [_.union(): lodash](https://lodash.com/docs/4.17.15#union)
- [Data.Set.union(): Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:union)
- [Set.union(): Python](https://www.programiz.com/python-programming/methods/set/union)

[compare]: https://github.com/nodef/extra-iterable/wiki/union
[map]: https://github.com/nodef/extra-iterable/wiki/unionOn
[:running:]: https://npm.runkit.com/@extra-iterable/union
[:vhs:]: https://asciinema.org/a/IjhDrdTCd8uhLF3YA1nkmaKiF
[:package:]: https://www.npmjs.com/package/@extra-iterable/union
[:moon:]: https://www.npmjs.com/package/@extra-iterable/union.min
