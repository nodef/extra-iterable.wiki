Lists all possible subsequences.

```javascript
iterable.subsequences(x);
// x: an iterable
// --> ...subsequences
```

```javascript
const iterable = require('extra-iterable');

[...iterable.subsequences([1, 2])];
// [ [], [ 1 ], [ 2 ], [ 1, 2 ] ]

[...iterable.subsequences([1, 2, 3])];
// [
//   [],       [ 1 ],
//   [ 2 ],    [ 1, 2 ],
//   [ 3 ],    [ 1, 3 ],
//   [ 2, 3 ], [ 1, 2, 3 ]
// ]
```

### references

- [Data.List.subsequences(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:subsequences)
