Lists all possible prefixes.

```javascript
iterable.prefixes(x);
// x: an iterable
// --> ...prefixes
```

```javascript
const iterable = require('extra-iterable');

[...iterable.prefixes([1, 2])];
// [ [], [ 1 ], [ 1, 2 ] ]

[...iterable.prefixes([1, 2, 3])];
// [ [], [ 1 ], [ 1, 2 ], [ 1, 2, 3 ] ]
```

### references

- [Data.List.inits(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:inits)
