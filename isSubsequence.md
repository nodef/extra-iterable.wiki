Checks if array has a subsequence.
> Alternatives: [compare], [map].

```javascript
array.isSubsequence(x, y, [fn]);
// x:  an array
// y:  subsequence?
// fn: compare function (a, b)
// --> true if subsequence
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.isSubsequence(x, [2, 4]);
// true

array.isSubsequence(x, [-2, -4]);
// false

array.isSubsequence(x, [-2, -4], (a, b) => Math.abs(a) - Math.abs(b));
// true
```

### references

- [Data.List.isSubsequenceOf(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[compare]: https://github.com/nodef/extra-array/wiki/isSubsequence
[map]: https://github.com/nodef/extra-array/wiki/isSubsequenceOn
