Checks if iterable starts with a prefix. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPath].

<br>

```javascript
iterable.hasPrefix(x, y, [fc], [fm]);
// x:  an iterable
// y:  prefix?
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const iterable = require("extra-iterable");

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

<br>
<br>


## References

- [Data.List.isPrefixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isPrefixOf)
- [List-Extra.isPrefixOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isPrefixOf)
- [String.prototype.startsWith: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/startsWith)
- [iterable-starts-with: @oprogramador](https://www.npmjs.com/package/iterable-starts-with)

[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[hasPrefix]: https://github.com/nodef/extra-iterable/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-iterable/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-iterable/wiki/hasSubsequence
[:running:]: https://npm.runkit.com/@extra-iterable/has-prefix
[:vhs:]: https://asciinema.org/a/343825
[:package:]: https://www.npmjs.com/package/@extra-iterable/has-prefix
[:moon:]: https://www.npmjs.com/package/@extra-iterable/has-prefix.min
[:ledger:]: https://unpkg.com/@extra-iterable/has-prefix/
[hasPath]: https://github.com/nodef/extra-iterable/wiki/hasPath
