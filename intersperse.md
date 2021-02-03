Place a separator between every value.

> Similar: [interleave], [intermix], [interpolate], [intersperse].

<br>

```javascript
function intersperse(x, v)
// x: an iterable
// v: separator
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3];
[...xiterable.intersperse(x, 10)];
// → [1, 10, 2, 10, 3]

var x = [1, 2, 3, 4];
[...xiterable.intersperse(x, 10)];
// → [1, 10, 2, 10, 3, 10, 4]
```

<br>
<br>


## References

- [Data.List.intersperse: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intersperse)
- [Data.List.intercalate: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intercalate)


[intersperse]: https://github.com/nodef/extra-iterable/wiki/intersperse
[intermix]: https://github.com/nodef/extra-iterable/wiki/intermix
[interpolate]: https://github.com/nodef/extra-iterable/wiki/interpolate
[interleave]: https://github.com/nodef/extra-iterable/wiki/interleave
