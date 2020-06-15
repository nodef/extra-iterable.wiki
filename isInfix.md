Checks if iterable contains an infix. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [isInfix], [searchInfix].<br>
> Similar: [isValue], [isPrefix], [isInfix], [isSuffix], [isSubsequence].

```javascript
iterable.isInfix(x, y, fc, [fm]);
// x:  an iterable
// y:  infix?
// fc: compare function (a, b)
// fm: map function (v, i, x)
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

iterable.isInfix(x, [-2, -3], null, v => Math.abs(v));
// true
```

### references

- [Data.List.isInfixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isInfixOf)
- [List-Extra.isInfixOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isInfixOf)

[:running:]: https://npm.runkit.com/@extra-iterable/is-infix
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-infix
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-infix.min
[:ledger:]: https://unpkg.com/@extra-iterable/is-infix/
[infix]: https://github.com/nodef/extra-iterable/wiki/infix
[infixes]: https://github.com/nodef/extra-iterable/wiki/infixes
[isInfix]: https://github.com/nodef/extra-iterable/wiki/isInfix
[:vhs:]: https://asciinema.org/a/331960
[searchInfix]: https://github.com/nodef/extra-iterable/wiki/searchInfix
[isValue]: https://github.com/nodef/extra-iterable/wiki/isValue
[isPrefix]: https://github.com/nodef/extra-iterable/wiki/isPrefix
[isSuffix]: https://github.com/nodef/extra-iterable/wiki/isSuffix
[isSubsequence]: https://github.com/nodef/extra-iterable/wiki/isSubsequence
