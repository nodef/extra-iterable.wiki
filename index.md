Gets zero-based index.
> Similar: [index], [indexRange], [length].

```javascript
iterable.index(x, i);
// x: an iterable
// i: index (-ve: from right)
```

```javascript
const iterable = require('extra-iterable');

var x = [2, 4, 6, 8];
iterable.index(x, 1);
// 1

iterable.index(x, -1);
// 3

iterable.index(x, -10);
// 0
```

### references

- [iterable.prototype.slice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/iterable/slice)

[index]: https://github.com/nodef/extra-iterable/wiki/index
[indexRange]: https://github.com/nodef/extra-iterable/wiki/indexRange
[length]: https://github.com/nodef/extra-iterable/wiki/length
