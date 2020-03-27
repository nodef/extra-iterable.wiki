Rotates values in iterable.
> Alternatives: [default], [update].

```javascript
iterable.rotate(x, n);
// x: an iterable
// n: rotate amount (-ve: left, +ve: right)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.rotate(x, 1);
// [4, 1, 2, 3]

iterable.rotate(x, 2);
// [3, 4, 1, 2]

iterable.rotate(x, -1);
// [2, 3, 4, 1]
```

### references

- [arr-rotate: @kevva](https://www.npmjs.com/package/arr-rotate)
- [Collections.rotate(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#rotate(java.util.List,%20int))

[default]: https://github.com/nodef/extra-iterable/wiki/rotate
[update]: https://github.com/nodef/extra-iterable/wiki/rotate$
