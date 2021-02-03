Check if value is an iterable.

> Alternatives: [is], [isList], [isIterator], [isOnce], [isMany].

<br>

```javascript
function is(v)
// v: a value
```

```javascript
const xiterable = require('extra-iterable');

xiterable.is([1, 2]);
// → true

xiterable.is("ab");
// → true

xiterable.is(1);
// → false
```

<br>
<br>


## References

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)


[isList]: https://github.com/nodef/extra-iterable/wiki/isList
[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
[isOnce]: https://github.com/nodef/extra-iterable/wiki/isOnce
[isMany]: https://github.com/nodef/extra-iterable/wiki/isMany
[is]: https://github.com/nodef/extra-iterable/wiki/is
