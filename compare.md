Compares two iterables.

```javascript
iterable.compare(x, y, [fn]);
// x:  an iterable
// y:  another iterable
// fn: compare function (a, b)
// --> x<y: -1, x=y: 0, x>y: 1
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2];
iterable.compare(x, [1, 2, 3]);
// -1

iterable.compare(x, [1, 2]);
// 0

iterable.compare(x, [1, -2]);
// 1

iterable.compare(x, [1, -2], (a, b) => Math.abs(a) - Math.abs(b));
// 0
```

### references

- [String.prototype.localeCompare(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
- [string::compare: cplusplus](http://www.cplusplus.com/reference/string/string/compare/)
- [String.Compare: .NET](https://docs.microsoft.com/en-us/dotnet/api/system.string.compare?view=netframework-4.8)
