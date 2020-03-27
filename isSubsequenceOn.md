Checks if array has a subsequence.
> Alternatives: [compare], [map].

```javascript
array.isSubsequenceOn(x, y, [fn], [ths]);
// x:   an array
// y:   subsequence?
// fn:  map function (v, i, x)
// ths: this argument
// --> true if subsequence
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.isSubsequenceOn(x, [2, 4]);
// true

array.isSubsequenceOn(x, [-2, -4]);
// false

array.isSubsequenceOn(x, [-2, -4], v => Math.abs(v));
// true
```

### references

- [Data.List.isSubsequenceOf(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[compare]: https://github.com/nodef/extra-array/wiki/isSubsequence
[map]: https://github.com/nodef/extra-array/wiki/isSubsequenceOn
