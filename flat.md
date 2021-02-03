Flatten nested iterable to given depth.

> Alternatives: [flat], [flatMap].

<br>

```javascript
function flat(x, n, fm, ft)
// x:  a nested iterable
// n:  maximum depth (-1 ⇒ all)
// fm: map function (v, i, x)
// ft: flatten test (v, i, x) [isList]
```

```javascript
const xiterable = require('extra-iterable');

var x = [[1, 2], [3, [4, [5]]]];
[...xiterable.flat(x)];
// → [1, 2, 3, 4, 5]

[...xiterable.flat(x, 1)];
// → [1, 2, 3, [4, [5]]]

[...xiterable.flat(x, 2)];
// → [1, 2, 3, 4, [5]]
```

<br>
<br>


## References

- [Array.prototype.flat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flat)
- [_.flatten: lodash](https://lodash.com/docs/#flatten)


[flatMap]: https://github.com/nodef/extra-iterable/wiki/flatMap
[flat]: https://github.com/nodef/extra-iterable/wiki/flat
