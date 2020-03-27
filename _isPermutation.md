Checks if iterable has a permutation.
> Alternatives: [compare], [map].

```javascript
iterable.isPermutation(x, y, [fn]);
// x:  an iterable
// y:  permutation?
// fn: compare function (a, b)
// --> true if permutation
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.isPermutation(x, [4, 3, 2, 1]);
// true

iterable.isPermutation(x, [3, -1, -2, 4]);
// false

iterable.isPermutation(x, [3, -1, -2, 4], (a, b) => Math.abs(a) - Math.abs(b));
// true
```

### references

- [Data.List.permutations(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:permutations)
- [List-Extra.isPermutationOf(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isPermutationOf)

[compare]: https://github.com/nodef/extra-iterable/wiki/isPermutation
[map]: https://github.com/nodef/extra-iterable/wiki/isPermutationOn
