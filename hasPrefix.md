Checks if iterable starts with a prefix. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence].

```javascript
iterable.isPrefix(x, y, [fc], [fm]);
// x:  an iterable
// y:  prefix?
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.hasPrefix(x, [1, 2]);
// true

iterable.hasPrefix(x, [-1, -2]);
// false

iterable.hasPrefix(x, [-1, -2], (a, b) => Math.abs(a) - Math.abs(b));
// true

iterable.hasPrefix(x, [-1, -2], null, v => Math.abs(v));
// true
```

### references

- [Data.List.isPrefixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isPrefixOf)
- [List-Extra.isPrefixOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isPrefixOf)
- [String.prototype.startsWith: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/startsWith)
- [iterable-starts-with: @oprogramador](https://www.npmjs.com/package/iterable-starts-with)

[:running:]: https://npm.runkit.com/@extra-iterable/is-prefix
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-prefix
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-prefix.min
[:ledger:]: https://unpkg.com/@extra-iterable/is-prefix/
[hasPrefix]: https://github.com/nodef/extra-iterable/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-iterable/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-iterable/wiki/hasSubsequence
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[:vhs:]: https://asciinema.org/a/339777
