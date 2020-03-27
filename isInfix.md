Checks if array contains an infix.
> Alternatives: [compare], [map].

```javascript
array.isInfix(x, y, [fn]);
// x:  an array
// y:  infix?
// fn: compare function (a, b)
// --> true if infix
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.isInfix(x, [2, 3]);
// true

array.isInfix(x, [-2, -3]);
// false

array.isInfix(x, [-2, -3], (a, b) => Math.abs(a) - Math.abs(b));
// true
```

### references

- [Data.List.isInfixOf(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isInfixOf)
- [List-Extra.isInfixOf(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isInfixOf)

[compare]: https://github.com/nodef/extra-array/wiki/isInfix
[map]: https://github.com/nodef/extra-array/wiki/isInfixOn
