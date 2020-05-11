Segregates values by similarity. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.partitionOn(x, [fn], [ths]);
// x:   an iterable
// fn:  map function (v, i, x)
// ths: this argument
// --> Map {key => values}
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.partitionOn(x, v => v % 2 == 0);
// Map(2) { false => [ 1, 3 ], true => [ 2, 4 ] }

var x = [1, 2, 3, 4, 5];
iterable.partitionOn(x, v => v % 3);
// Map(3) { 1 => [ 1, 4 ], 2 => [ 2, 5 ], 0 => [ 3 ] }
```

### references

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[compare]: https://github.com/nodef/extra-iterable/wiki/partition
[map]: https://github.com/nodef/extra-iterable/wiki/partitionOn
[:running:]: https://npm.runkit.com/@extra-iterable/partition-on
[:package:]: https://www.npmjs.com/package/@extra-iterable/partition-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/partition-on.min
[:vhs:]: https://asciinema.org/a/328768
[:ledger:]: https://unpkg.com/@extra-iterable/partition-on/
