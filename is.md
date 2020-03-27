Checks if value is iterable.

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
