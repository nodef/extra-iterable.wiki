Gets index range of part of array.
> Similar: [index], [indexRange], [length].

```javascript
array.indexRange(x, [i], [I]);
// x: an array
// i: start index (-ve: from right) (0)
// I: end index   (-ve: from right) (end)
// --> [start index, end index]
```

```javascript
const array = require('extra-array');

var x = [2, 4, 6, 8];
array.indexRange(x, 1);
// [1, 4]

array.indexRange(x, 1, -1);
// [1, 3]

array.indexRange(x, 1, -10);
// [1, 1]
```

### references

- [Array.prototype.slice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

[index]: https://github.com/nodef/extra-array/wiki/index
[indexRange]: https://github.com/nodef/extra-array/wiki/indexRange
[length]: https://github.com/nodef/extra-array/wiki/length
