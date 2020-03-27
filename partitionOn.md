Breaks array into values, by map.
> Alternatives: [compare], [map].

```javascript
array.partitionOn(x, [fn], [ths]);
// x:   an array
// fn:  map function (v, i, x)
// ths: this argument
// --> {key => [...values]}
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.partitionOn(x, v => v % 2 == 0);
// Map { false => [ 1, 3 ], true => [ 2, 4 ] }

var x = [1, 2, 3, 4, 5];
array.partitionOn(x, v => v % 3);
// Map { 1 => [ 1, 4 ], 2 => [ 2, 5 ], 0 => [ 3 ] }
```

### references

- [Data.List.partition(): Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[compare]: https://github.com/nodef/extra-array/wiki/partition
[map]: https://github.com/nodef/extra-array/wiki/partitionOn
