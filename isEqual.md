Checks if two iterables are equal.

```javascript
iterable.isEqual(x, y, [fn]);
// x:  an iterable
// y:  another iterable
// fn: compare function (a, b)
// --> true if equal
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2];
iterable.isEqual(x, [1, 2]);
// true

iterable.isEqual(x, [11, 12]);
// false

iterable.isEqual(x, [11, 12], (a, b) => (a % 10) - (b % 10));
// true
```

### references

- [is-iterables-equal: @teaegg](https://www.npmjs.com/package/is-iterables-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)
