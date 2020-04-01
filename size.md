Counts the number of values.
> Similar: [index], [indexRange], [size].

```javascript
iterable.size(x, i, I);
// x: an iterable
// i: start index (0)
// I: end index (end)
```

```javascript
const iterable = require('extra-iterable');

var x = [2, 4, 6, 8];
iterable.size(x);
// 4

iterable.size(x, 1);
// 3

iterable.size(x, 1, 3);
// 2
```

### references

- [Array.prototype.slice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

[index]: https://github.com/nodef/extra-iterable/wiki/index
[indexRange]: https://github.com/nodef/extra-iterable/wiki/indexRange
[length]: https://github.com/nodef/extra-iterable/wiki/length
[size]: https://github.com/nodef/iterable/wiki/size
