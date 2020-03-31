Checks if value is an iterator (can iterate only once).
> Alternatives: [is], [isList], [isIterator].

```javascript
iterable.isIterator(v);
// v: a value
```

```javascript
const iterable = require('extra-iterable');

iterable.isIterator([1, 2]);
// false

iterable.isIterator(new Set([1, 2]));
// false

iterable.isIterator([1, 2].values());
// true
```

### references

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)

[is]: https://github.com/nodef/extra-iterable/wiki/is
[isList]: https://github.com/nodef/extra-iterable/wiki/isList
[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
