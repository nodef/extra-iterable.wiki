Lists all possible permutations.

```javascript
iterable.permutations(x);
// x: an iterable
// --> ...permutations
```

```javascript
const iterable = require('extra-iterable');

[...iterable.permutations([1, 2])];
// [ [ 1, 2 ], [ 2, 1 ] ]

[...iterable.permutations([1, 2, 3])];
// [
//   [ 1, 2, 3 ],
//   [ 2, 1, 3 ],
//   [ 1, 3, 2 ],
//   [ 3, 1, 2 ],
//   [ 2, 3, 1 ],
//   [ 3, 2, 1 ]
// ]
```

### references

- [Data.List.permutations(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:permutations)
