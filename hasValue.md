Checks if iterable has a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPath].<br>
> Similar: [values], [hasValue], [searchValue].

<br>

```javascript
iterable.hasValue(x, v, [fc], [fm]);
// x:  an iterable
// v:  value?
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, -3];
iterable.hasValue(x, 3);
// false

iterable.hasValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// true

iterable.hasValue(x, 3, null, v => Math.abs(v));
// true
```

[values]: https://github.com/nodef/extra-iterable/wiki/values
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[searchValue]: https://github.com/nodef/extra-iterable/wiki/searchValue
[hasPrefix]: https://github.com/nodef/extra-iterable/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-iterable/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-iterable/wiki/hasSubsequence
[:running:]: https://npm.runkit.com/@extra-iterable/has-value
[:vhs:]: https://asciinema.org/a/343828
[:package:]: https://www.npmjs.com/package/@extra-iterable/has-value
[:moon:]: https://www.npmjs.com/package/@extra-iterable/has-value.min
[:ledger:]: https://unpkg.com/@extra-iterable/has-value/
[hasPath]: https://github.com/nodef/extra-iterable/wiki/hasPath
