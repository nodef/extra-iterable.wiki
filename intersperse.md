Places values of an iterable between another.

```javascript
iterable.interleave(x, y, [m], [n]);
// x: an iterable
// y: another iterable
// m: number of values from x (1)
// n: number of values from y (1)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3];
[...iterable.intersperse(x, 10)];
// [ 1, 10, 2, 10, 3 ]

var x = [1, 2, 3, 4];
[...iterable.intersperse(x, 10)];
// [ 1, 10, 2, 10, 3, 10, 4 ]
```

### references

- [Data.List.intersperse: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intersperse)
- [Data.List.intercalate: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intercalate)
