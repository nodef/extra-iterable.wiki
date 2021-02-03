Compares two iterables. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [compare], [isEqual].

<br>

```javascript
iterable.compare(x, y, [fc], [fm]);
// x:  an iterable
// y:  another iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
// --> x<y: -1, x=y: 0, x>y: 1
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2];
var y = [1, 2, 3];
iterable.compare(x, y);
// -1

var y = [1, 2];
iterable.compare(x, y);
// 0

var y = [1, -2];
iterable.compare(x, y);
// 1

iterable.compare(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// 0

iterable.compare(x, y, null, v => Math.abs(v));
// 0
```

<br>
<br>


## References

- [String.prototype.localeCompare: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
- [string::compare: cplusplus](http://www.cplusplus.com/reference/string/string/compare/)
- [String.Compare: .NET](https://docs.microsoft.com/en-us/dotnet/api/system.string.compare?view=netframework-4.8)

[:running:]: https://npm.runkit.com/@extra-iterable/compare
[:package:]: https://www.npmjs.com/package/@extra-iterable/compare
[:moon:]: https://www.npmjs.com/package/@extra-iterable/compare.min
[:ledger:]: https://unpkg.com/@extra-iterable/compare/
[compare]: https://github.com/nodef/extra-iterable/wiki/compare
[isEqual]: https://github.com/nodef/extra-iterable/wiki/isEqual
[:vhs:]: https://asciinema.org/a/339724
