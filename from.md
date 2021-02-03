Convert an iterable-like to iterable.

> Alternatives: [from], [fromIterator], [fromRange], [fromInvocation], [fromApplication].<br>
> Similar: [isIterator], [iterator], [from].

<br>

```javascript
function from(x)
// x: an iterator/iterable
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2].xiterable.values();
var xi = x[Symbol.iterator]();
[...xiterable.from(xi)];
// → [1, 2]
```

<br>
<br>


## References

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)


[iterator]: https://github.com/nodef/extra-iterable/wiki/iterator
[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
[fromRange]: https://github.com/nodef/extra-iterable/wiki/fromRange
[fromApplication]: https://github.com/nodef/extra-iterable/wiki/fromApplication
[fromInvocation]: https://github.com/nodef/extra-iterable/wiki/fromInvocation
[from]: https://github.com/nodef/extra-iterable/wiki/from
[fromIterator]: https://github.com/nodef/extra-iterable/wiki/fromIterator
