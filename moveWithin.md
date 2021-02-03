Move part of iterable within.

> Similar: [copy], [copyWithin], [moveWithin].

<br>

```javascript
function moveWithin(x, j, i, I)
// x: an iterable
// j: write index [0]
// i: read start index [0]
// I: read end index [END]
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5, 6];
[...xiterable.moveWithin(x, 0, 1, 3)];
// → [2, 3, 1, 4, 5, 6] (2,3 to left)

[...xiterable.moveWithin(x, 6, 3, 5)];
// → [1, 2, 3, 6, 4, 5] (4,5 to right)
```

<br>
<br>


## References

- [Array.prototype.copyWithin: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)
- [immutable-prototype: @azu](https://github.com/azu/immutable-prototype)
- [array-move: @sindresorhus](https://www.npmjs.com/package/array-move)


[copyWithin]: https://github.com/nodef/extra-iterable/wiki/copyWithin
[moveWithin]: https://github.com/nodef/extra-iterable/wiki/moveWithin
[copy]: https://github.com/nodef/extra-iterable/wiki/copy
