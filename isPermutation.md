Checks if array has a permutation.
> Alternatives: [compare], [map].

```javascript
array.isPermutation(x, y, [fn]);
// x:  an array
// y:  permutation?
// fn: compare function (a, b)
// --> true if permutation
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.isPermutation(x, [4, 3, 2, 1]);
// true

array.isPermutation(x, [3, -1, -2, 4]);
// false

array.isPermutation(x, [3, -1, -2, 4], (a, b) => Math.abs(a) - Math.abs(b));
// true
```

### references

- [Data.List.permutations(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:permutations)
- [List-Extra.isPermutationOf(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isPermutationOf)

[compare]: https://github.com/nodef/extra-array/wiki/isPermutation
[map]: https://github.com/nodef/extra-array/wiki/isPermutationOn
