Flatten nested iterable, based on map function.

> Alternatives: [flat], [flatMap].

<br>

```javascript
function flatMap(x, fm, ft)
// x:  a nested iterable
// fm: map function (v, i, x)
// ft: flatten test (v, i, x) [isList]
```

```javascript
const xiterable = require('extra-iterable');

var x = [[1, 2], [3, [4, [5]]]];
[...xiterable.flatMap(x)];
// → [1, 2, 3, [4, [5]]]

[...xiterable.flatMap(x, v => xiterable.flat(v, 1))];
// → [1, 2, 3, 4, [5]]

[...xiterable.flatMap(x, v => xiterable.flat(v))];
// → [1, 2, 3, 4, 5]
```

<br>
<br>


## References

- [Array.prototype.flatMap: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flatMap)
- [_.flatten: lodash](https://lodash.com/docs/#flatten)


[flatMap]: https://github.com/nodef/extra-iterable/wiki/flatMap
[flat]: https://github.com/nodef/extra-iterable/wiki/flat
