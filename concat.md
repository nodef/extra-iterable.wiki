Appends iterables to the end.
> Alternatives: [default], [update].

```javascript
iterable.concat(x, ...ys);
// x:  an iterable
// ys: iterables to append
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2];
iterable.concat(x, [3,  4]);
// [1, 2, 3, 4]

var y = [5, 6];
iterable.concat(x, y, y);
// [
//   1, 2,
//   5, 6, 5, 6
// ]
```

### references

- [iterable.prototype.concat(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/iterable/concat)

[default]: https://github.com/nodef/extra-iterable/wiki/concat
[update]: https://github.com/nodef/extra-iterable/wiki/concat$
