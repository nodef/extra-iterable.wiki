Converts an iterator to iterable.
> Similar: [from], [iterator].

```javascript
iterable.from(v);
// x: an iterable
```

```javascript
const iterable = require('extra-iterable');

iterable.from([1, 2]);
// [1, 2]

iterable.from(new Set([1, 2]));
// Set(2) {1, 2}

iterable.from([1, 2].values());
// [1, 2]
```

### references

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)

[from]: https://github.com/nodef/extra-iterable/wiki/from
[iterator]: https://github.com/nodef/extra-iterable/wiki/iterator
