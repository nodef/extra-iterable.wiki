Joins values together.

```javascript
iterable.join(x, [sep]);
// x:   an iterable
// sep: separator (,)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2];
iterable.join(x);
// '1,2'

iterable.join(x, ' : ');
// '1 : 2'
```

### references

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)

[is]: https://github.com/nodef/extra-iterable/wiki/is
[isList]: https://github.com/nodef/extra-iterable/wiki/isList
[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
