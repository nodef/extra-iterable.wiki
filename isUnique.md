Checks if there are no duplicate values.
> Alternatives: [compare], [map].

```javascript
array.isUnique(x, [fn]);
// x:  an array
// fn: compare function (a, b)
// --> true if no duplicates
```

```javascript
const array = require('extra-array');

var x = [1, 2, -1, -2];
array.isUnique(x);
// true

array.isUnique(x, (a, b) => Math.abs(a) - Math.abs(b));
// false
```

### references

- [is-array-uniq: @Richienb](https://www.npmjs.com/package/is-array-uniq)
- [Data.List.Unique.isUnique(): Haskell](https://hackage.haskell.org/package/Unique-0.4.7.7/docs/Data-List-Unique.html#v:isUnique)
- [List-Extra.allDifferent(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#allDifferent)
- [List-Extra.allDifferentBy(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#allDifferentBy)

[compare]: https://github.com/nodef/extra-array/wiki/isUnique
[map]: https://github.com/nodef/extra-array/wiki/isUniqueOn
