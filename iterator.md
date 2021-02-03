Get iterator of an iterable.

> Similar: [isIterator], [iterator], [from].

<br>

```javascript
function iterator(x)
// x: an iterable
```

```javascript
const xiterable = require('extra-iterable');

xiterable.iterator([1, 2]);
// Object [Array Iterator] {}

xiterable.iterator(new xiterable.Set([1, 2]));
// → [Set Iterator] { 1, 2 }
```

<br>
<br>


## References

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)


[iterator]: https://github.com/nodef/extra-iterable/wiki/iterator
[from]: https://github.com/nodef/extra-iterable/wiki/from
[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
