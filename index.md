Gets zero-based index.
> Similar: [index], [indexRange], [length].

```javascript
array.index(x, i);
// x: an array
// i: index (-ve: from right)
```

```javascript
const array = require('extra-array');

var x = [2, 4, 6, 8];
array.index(x, 1);
// 1

array.index(x, -1);
// 3

array.index(x, -10);
// 0
```

### references

- [Array.prototype.slice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

[index]: https://github.com/nodef/extra-array/wiki/index
[indexRange]: https://github.com/nodef/extra-array/wiki/indexRange
[length]: https://github.com/nodef/extra-array/wiki/length
