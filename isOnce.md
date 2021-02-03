Check if an iterable can iterated only once.

> Alternatives: [is], [isList], [isIterator], [isOnce], [isMany].<br>
> Similar: [isOnce], [isMany], [toMany].

<br>

```javascript
function isOnce(x)
// x: an iterable
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
xiterable.isOnce(x);
// → false

xiterable.isOnce(x.xiterable.values());
// → true
```

[is]: https://github.com/nodef/extra-iterable/wiki/is
[isList]: https://github.com/nodef/extra-iterable/wiki/isList
[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
[isOnce]: https://github.com/nodef/extra-iterable/wiki/isOnce
[isMany]: https://github.com/nodef/extra-iterable/wiki/isMany
[toMany]: https://github.com/nodef/extra-iterable/wiki/toMany
