Lists all possible infixes.

```javascript
iterable.infixes(x);
// x: an iterable
// --> ...infixes
```

```javascript
const iterable = require('extra-iterable');

[...iterable.infixes([1, 2])];
// [ [], [ 1 ], [ 1, 2 ], [ 2 ] ]

[...iterable.infixes([1, 2, 3])];
// [ [], [ 1 ], [ 1, 2 ], [ 1, 2, 3 ], [ 2 ], [ 2, 3 ], [ 3 ] ]
```

### references

- [Data.List.infixes(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:infixes)
