Checks if iterable has a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [values], [isValue], [searchValue].<br>
> Similar: [isValue], [isPrefix], [isInfix], [isSuffix], [isSubsequence].

```javascript
iterable.isValue(x, v, [fc], [fm]);
// x:  an iterable
// v:  value?
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3];
iterable.isValue(x, 3);
// false

iterable.isValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// true

iterable.isValue(x, 3, null, v => Math.abs(v));
// true
```

[:running:]: https://npm.runkit.com/@extra-iterable/is-value
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-value
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-value.min
[:ledger:]: https://unpkg.com/@extra-iterable/is-value/
[value]: https://github.com/nodef/extra-iterable/wiki/value
[values]: https://github.com/nodef/extra-iterable/wiki/values
[isValue]: https://github.com/nodef/extra-iterable/wiki/isValue
[isPrefix]: https://github.com/nodef/extra-iterable/wiki/isPrefix
[isInfix]: https://github.com/nodef/extra-iterable/wiki/isInfix
[isSuffix]: https://github.com/nodef/extra-iterable/wiki/isSuffix
[isSubsequence]: https://github.com/nodef/extra-iterable/wiki/isSubsequence
[:vhs:]: https://asciinema.org/a/339781
[searchValue]: https://github.com/nodef/extra-iterable/wiki/searchValue
