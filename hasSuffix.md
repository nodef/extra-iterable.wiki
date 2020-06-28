Checks if iterable ends with a suffix. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence].

```javascript
iterable.isSuffix(x, y, fc, [fm]);
// x:  an iterable
// y:  suffix?
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.hasSuffix(x, [3, 4]);
// true

iterable.hasSuffix(x, [-3, -4]);
// false

iterable.hasSuffix(x, [-3, -4], (a, b) => Math.abs(a) - Math.abs(b));
// true

iterable.hasSuffix(x, [-3, -4], null, v => Math.abs(v));
// true
```

### references

- [Data.List.isSuffixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSuffixOf)
- [List-Extra.isSuffixOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSuffixOf)
- [String.prototype.endsWith: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/endsWith)
- [ends-with: @jonschlinkert](https://www.npmjs.com/package/ends-with)

[:running:]: https://npm.runkit.com/@extra-iterable/is-suffix
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-suffix
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-suffix.min
[:ledger:]: https://unpkg.com/@extra-iterable/is-suffix/
[hasPrefix]: https://github.com/nodef/extra-iterable/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-iterable/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-iterable/wiki/hasSubsequence
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[:vhs:]: https://asciinema.org/a/339779
