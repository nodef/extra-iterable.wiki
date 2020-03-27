Checks if two arrays are equal.

```javascript
array.isEqual(x, y, [fn]);
// x:  an array
// y:  another array
// fn: compare function (a, b)
// --> true if equal
```

```javascript
const array = require('extra-array');

var x = [1, 2];
array.isEqual(x, [1, 2]);
// true

array.isEqual(x, [11, 12]);
// false

array.isEqual(x, [11, 12], (a, b) => (a % 10) - (b % 10));
// true
```

### references

- [is-arrays-equal: @teaegg](https://www.npmjs.com/package/is-arrays-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)
