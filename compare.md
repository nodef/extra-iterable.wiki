Compare two iterables.

> Similar: [compare], [isEqual].

<br>

```javascript
function compare(x, y, fc, fm)
// x:  an iterable
// y:  another iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2];
var y = [1, 2, 3];
xiterable.compare(x, y);
// -1

var y = [1, 2];
xiterable.compare(x, y);
// 0

var y = [1, -2];
xiterable.compare(x, y);
// 1

xiterable.compare(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// 0

xiterable.compare(x, y, null, v => Math.abs(v));
// 0
```

<br>
<br>


## References

- [String.prototype.localeCompare: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
- [string::compare: cplusplus](http://www.cplusplus.com/reference/string/string/compare/)
- [String.Compare: .NET](https://docs.microsoft.com/en-us/dotnet/api/system.string.compare?view=netframework-4.8)


[isEqual]: https://github.com/nodef/extra-iterable/wiki/isEqual
[compare]: https://github.com/nodef/extra-iterable/wiki/compare
