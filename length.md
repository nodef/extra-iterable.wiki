Gets length of part of iterable.
> Similar: [index], [indexRange], [length].

```javascript
iterable.length(x, [i], [I]);
// x: an iterable
// i: start index (-ve: from right) (0)
// I: end index   (-ve: from right) (end)
```

```javascript
const iterable = require('extra-iterable');

var x = [2, 4, 6, 8];
iterable.length(x, 1);
// 3

iterable.length(x, 1, -1);
// 2

iterable.length(x, 1, -10);
// 0
```

### references

- [iterable.prototype.slice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/iterable/slice)

[index]: https://github.com/nodef/extra-iterable/wiki/index
[indexRange]: https://github.com/nodef/extra-iterable/wiki/indexRange
[length]: https://github.com/nodef/extra-iterable/wiki/length
