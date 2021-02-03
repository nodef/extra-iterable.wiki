Place values of an iterable between another.

> Similar: [interleave], [intermix], [interpolate], [intersperse].

<br>

```javascript
function intermix(x, y, m, n, s, t)
// x: an iterable
// y: another iterable
// m: number of values from x [1]
// n: number of values from y [1]
// s: step size for x [m]
// t: step size for y [n]
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
var y = [10, 20, 30];
[...xiterable.intermix(x, [10])];
// → [1, 10, 2, 10, 3, 10, 4]

[...xiterable.intermix(x, y)];
// → [1, 10, 2, 20, 3, 30, 4]

[...xiterable.intermix(x, y, 2)];
// → [1, 2, 10, 3, 4]

[...xiterable.intermix(x, y, 1, 2)];
// → [1, 10, 20, 2, 30, 10, 3, 20, 30, 4]
```

<br>
<br>


## References

- [Data.List.intersperse: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intersperse)
- [Data.List.intercalate: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intercalate)


[intermix]: https://github.com/nodef/extra-iterable/wiki/intermix
[intersperse]: https://github.com/nodef/extra-iterable/wiki/intersperse
[interpolate]: https://github.com/nodef/extra-iterable/wiki/interpolate
[interleave]: https://github.com/nodef/extra-iterable/wiki/interleave
