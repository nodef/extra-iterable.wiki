Merge values from sorted iterables.

> Similar: [sort], [merge].

<br>

```javascript
function merge(xs, fc, fm)
// xs: iterables
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 3, 5, 7];
var y = [2, 4, 8];
[...xiterable.merge([x, y])];
// → [
//   1, 2, 3, 4,
//   5, 7, 8
//]

var y = [-2, -4, -8];
[...xiterable.merge([x, y], (a, b) => Math.abs(a) - Math.abs(b))];
// → [
//   1, -2,  3, -4,
//   5,  7, -8
//]

[...xiterable.merge([x, y], null, v => Math.abs(v))];
// → [
//   1, -2,  3, -4,
//   5,  7, -8
//]
```

<br>
<br>


## References

- [Data.Lists.mergeBy: Haskell](https://hackage.haskell.org/package/lists-0.4.2/docs/Data-Lists.html#v:mergeBy)
- [Data.List.Utils.mergeBy: Haskell](https://hackage.haskell.org/package/MissingH-1.4.2.1/docs/Data-List-Utils.html#v:mergeBy)
- [itertools.merge: Rust](https://docs.rs/itertools/0.9.0/itertools/fn.merge.html)
- [merge-sorted: @mvayngrib](https://www.npmjs.com/package/merge-sorted)
- [merge-k-sorted-arrays: @jedwards1211](https://www.npmjs.com/package/merge-k-sorted-arrays)


[merge]: https://github.com/nodef/extra-iterable/wiki/merge
