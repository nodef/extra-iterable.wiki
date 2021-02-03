Moves part of iterable within. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [copy], [copyWithin], [moveWithin].

<br>

```javascript
iterable.moveWithin(x, [j], [i], [I]);
// x: an iterable
// j: write index (0)
// i: read start index (0)
// I: read end index (X)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4, 5, 6];
[...iterable.moveWithin(x, 0, 1, 3)];
// [ 2, 3, 1, 4, 5, 6 ] (2,3 to left)

[...iterable.moveWithin(x, 6, 3, 5)];
// [ 1, 2, 3, 6, 4, 5 ] (4,5 to right)
```

<br>
<br>


## References

- [Array.prototype.copyWithin: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)
- [array-move: @sindresorhus](https://www.npmjs.com/package/array-move)

[copy]: https://github.com/nodef/extra-iterable/wiki/copy
[copyWithin]: https://github.com/nodef/extra-iterable/wiki/copyWithin
[moveWithin]: https://github.com/nodef/extra-iterable/wiki/moveWithin
[:running:]: https://npm.runkit.com/@extra-iterable/move-within
[:vhs:]: https://asciinema.org/a/342324
[:package:]: https://www.npmjs.com/package/@extra-iterable/move-within
[:moon:]: https://www.npmjs.com/package/@extra-iterable/move-within.min
[:ledger:]: https://unpkg.com/@extra-iterable/move-within/
