Check if iterable has a value.

> Alternatives: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPath].<br>
> Similar: [values], [hasValue], [searchValue].

<br>

```javascript
function hasValue(x, v, fc, fm)
// x:  an iterable
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, -3];
xiterable.hasValue(x, 3);
// → false

xiterable.hasValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// → true

xiterable.hasValue(x, 3, null, v => Math.abs(v));
// → true
```

[values]: https://github.com/nodef/extra-iterable/wiki/values
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[searchValue]: https://github.com/nodef/extra-iterable/wiki/searchValue
[hasPrefix]: https://github.com/nodef/extra-iterable/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-iterable/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-iterable/wiki/hasSubsequence
[hasPath]: https://github.com/nodef/extra-iterable/wiki/hasPath
