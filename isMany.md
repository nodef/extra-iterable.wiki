Check if an iterable can be iterated many times.

> Alternatives: [is], [isList], [isIterator], [isOnce], [isMany].<br>
> Similar: [isOnce], [isMany], [toMany].

<br>

```javascript
function isMany(x)
// x: an iterable
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
xiterable.isMany(x);
// → true

xiterable.isMany(x.xiterable.values());
// → false
```


[isOnce]: https://github.com/nodef/extra-iterable/wiki/isOnce
[isMany]: https://github.com/nodef/extra-iterable/wiki/isMany
[toMany]: https://github.com/nodef/extra-iterable/wiki/toMany
[is]: https://github.com/nodef/extra-iterable/wiki/is
[isList]: https://github.com/nodef/extra-iterable/wiki/isList
[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
