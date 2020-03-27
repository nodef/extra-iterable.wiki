Checks if iterable contains an infix.
> Alternatives: [compare], [map].

```javascript
iterable.isInfix(x, y, [fn]);
// x:  an iterable
// y:  infix?
// fn: compare function (a, b)
// --> true if infix
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.isInfix(x, [2, 3]);
// true

iterable.isInfix(x, [-2, -3]);
// false

iterable.isInfix(x, [-2, -3], (a, b) => Math.abs(a) - Math.abs(b));
// true
```

### references

- [Data.List.isInfixOf(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isInfixOf)
- [List-Extra.isInfixOf(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isInfixOf)

[compare]: https://github.com/nodef/extra-iterable/wiki/isInfix
[map]: https://github.com/nodef/extra-iterable/wiki/isInfixOn
