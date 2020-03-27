Checks if value is a list (not string).

```javascript
iterable.isList(v);
// v: value
// --> true if list
```

```javascript
const iterable = require('extra-iterable');

iterable.isList([1, 2]);
// true

iterable.isList('ab');
// false

iterable.isList(1);
// false
```

### references

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)
