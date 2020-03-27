Rotates values in array.
> Alternatives: [default], [update].

```javascript
array.rotate(x, n);
// x: an array
// n: rotate amount (-ve: left, +ve: right)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.rotate(x, 1);
// [4, 1, 2, 3]

array.rotate(x, 2);
// [3, 4, 1, 2]

array.rotate(x, -1);
// [2, 3, 4, 1]
```

### references

- [arr-rotate: @kevva](https://www.npmjs.com/package/arr-rotate)
- [Collections.rotate(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#rotate(java.util.List,%20int))

[default]: https://github.com/nodef/extra-array/wiki/rotate
[update]: https://github.com/nodef/extra-array/wiki/rotate$
