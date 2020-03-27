Lists all possible suffixes.

```javascript
array.suffixes(x);
// x: an array
// --> ...suffixes
```

```javascript
const array = require('extra-array');

[...array.suffixes([1, 2])];
// [ [ 1, 2 ], [ 2 ], [] ]

[...array.suffixes([1, 2, 3])];
// [ [ 1, 2, 3 ], [ 2, 3 ], [ 3 ], [] ]
```

### references

- [Data.List.tails(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tails)
