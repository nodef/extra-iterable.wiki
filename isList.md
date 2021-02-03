Check if value is a list (iterable & !string).

> Alternatives: [is], [isList], [isIterator], [isOnce], [isMany].

<br>

```javascript
function isList(v)
// v: a value
```

```javascript
const xiterable = require('extra-iterable');

xiterable.isList([1, 2]);
// → true

xiterable.isList("ab");
// → false

xiterable.isList(1);
// → false
```

[is]: https://github.com/nodef/extra-iterable/wiki/is
[isList]: https://github.com/nodef/extra-iterable/wiki/isList
[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
[isOnce]: https://github.com/nodef/extra-iterable/wiki/isOnce
[isMany]: https://github.com/nodef/extra-iterable/wiki/isMany
