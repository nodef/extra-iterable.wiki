Lists all possible suffixes.

```javascript
iterable.suffixes(x);
// x: an iterable
// --> ...suffixes
```

```javascript
const iterable = require('extra-iterable');

[...iterable.suffixes([1, 2])];
// [ [ 1, 2 ], [ 2 ], [] ]

[...iterable.suffixes([1, 2, 3])];
// [ [ 1, 2, 3 ], [ 2, 3 ], [ 3 ], [] ]
```

### references

- [Data.List.tails(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tails)
