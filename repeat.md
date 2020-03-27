Repeats an array given times.

```javascript
array.repeat(x, n)
// x: an array
// n: times
```

```javascript
const array = require('extra-array');

var x = [1, 2];
array.repeat(x, 2);
// [1, 2, 1, 2]

array.repeat(x, 3);
// [1, 2, 1, 2, 1, 2]
```

### references

- [String.prototype.repeat(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/repeat)
- [Collections.nCopies(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#nCopies(int,%20T))
