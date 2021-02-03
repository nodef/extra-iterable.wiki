Check if value is an iterator.

> Alternatives: [is], [isList], [isIterator], [isOnce], [isMany].<br>
> Similar: [isIterator], [iterator], [from].

<br>

```javascript
function isIterator(v)
// v: a value
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2];
xiterable.isIterator(x);
// → false

xiterable.isIterator(x[Symbol.iterator]());
// → true

xiterable.isIterator(x.xiterable.values());
// → true
```

<br>
<br>


## References

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)


[isList]: https://github.com/nodef/extra-iterable/wiki/isList
[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
[isOnce]: https://github.com/nodef/extra-iterable/wiki/isOnce
[isMany]: https://github.com/nodef/extra-iterable/wiki/isMany
[iterator]: https://github.com/nodef/extra-iterable/wiki/iterator
[from]: https://github.com/nodef/extra-iterable/wiki/from
[is]: https://github.com/nodef/extra-iterable/wiki/is
