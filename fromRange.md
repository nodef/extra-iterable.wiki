Generate iterable from given number range.

> Alternatives: [from], [fromIterator], [fromRange], [fromInvocation], [fromApplication].

<br>

```javascript
function fromRange(v, V, dv)
// v:  start number [0]
// V:  stop number, excluding [END]
// dv: step size [1]
```

```javascript
const xiterable = require('extra-iterable');

[...xiterable.fromRange(0, 4)];
// → [0, 1, 2, 3]

[...xiterable.fromRange(0, 8, 2)];
// → [0, 2, 4, 6]
```

[from]: https://github.com/nodef/extra-iterable/wiki/from
[fromRange]: https://github.com/nodef/extra-iterable/wiki/fromRange
[fromApplication]: https://github.com/nodef/extra-iterable/wiki/fromApplication
[fromInvocation]: https://github.com/nodef/extra-iterable/wiki/fromInvocation
[fromIterator]: https://github.com/nodef/extra-iterable/wiki/fromIterator
