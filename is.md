Checks if value is iterable.
> Alternatives: [is], [isList].

```javascript
iterable.is(v);
// v: value
// --> true if iterable
```

```javascript
const iterable = require('extra-iterable');

iterable.is([1, 2]);
// true

iterable.is('ab');
// true

iterable.is(1);
// false
```

### references

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)

[is]: https://github.com/nodef/extra-iterable/wiki/is
[isList]: https://github.com/nodef/extra-iterable/wiki/isList
