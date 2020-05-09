Joins values together. [:running:] [:vhs:] [:package:] [:moon:]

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
[:running:]: https://npm.runkit.com/@extra-iterable/join
[:vhs:]: https://asciinema.org/a/SEThv0299bgfjmnWfpWmMign9
[:package:]: https://www.npmjs.com/package/@extra-iterable/join
[:moon:]: https://www.npmjs.com/package/@extra-iterable/join.min
