Place values from iterables alternately.

> Similar: [interleave], [intermix], [interpolate], [intersperse].

<br>

```javascript
function interleave(xs)
// xs: iterables
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
var y = [10, 20, 30, 40];
[...xiterable.interleave([x, y])];
// → [1, 10, 2, 20, 3, 30, 4, 40]

var y = [10, 20];
[...xiterable.interleave([x, y])];
// → [1, 10, 2, 20, 3, 4]
```

<br>
<br>


## References

- [Data.List.intersperse: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intersperse)
- [Data.List.intercalate: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intercalate)
- [itertools.interleave: Rust](https://docs.rs/itertools/0.6.0/itertools/structs/struct.Interleave.html)


[intersperse]: https://github.com/nodef/extra-iterable/wiki/intersperse
[intermix]: https://github.com/nodef/extra-iterable/wiki/intermix
[interpolate]: https://github.com/nodef/extra-iterable/wiki/interpolate
[interleave]: https://github.com/nodef/extra-iterable/wiki/interleave
