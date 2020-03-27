Gets a part of iterable.
> Alternatives: [default], [update].

```javascript
iterable.slice(x, [i], [I]);
// x: an iterable
// i: start index (0)
// I: end index (end)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
iterable.slice(x, 2);
// [3, 4, 5]

iterable.slice(x, 2, 4);
// [3, 4]
```

### references

- [iterable.prototype.slice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/iterable/slice)

[default]: https://github.com/nodef/extra-iterable/wiki/slice
[update]: https://github.com/nodef/extra-iterable/wiki/slice$
