Lists all possible subsequences.

```javascript
array.subsequences(x);
// x: an array
// --> ...subsequences
```

```javascript
const array = require('extra-array');

[...array.subsequences([1, 2])];
// [ [], [ 1 ], [ 2 ], [ 1, 2 ] ]

[...array.subsequences([1, 2, 3])];
// [
//   [],       [ 1 ],
//   [ 2 ],    [ 1, 2 ],
//   [ 3 ],    [ 1, 3 ],
//   [ 2, 3 ], [ 1, 2, 3 ]
// ]
```

### references

- [Data.List.subsequences(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:subsequences)
