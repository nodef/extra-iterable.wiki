Moves part of array within. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [copy], [copyWithin], [moveWithin].

```javascript
array.moveWithin(x, [j], [i], [I]);
// x: an array
// j: write index (0)
// i: read start index (0)
// I: read end index (end)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5, 6];
[...iterable.moveWithin(x, 0, 1, 3)];
// [ 2, 3, 1, 4, 5, 6 ] (2,3 to left)

[...iterable.moveWithin(x, 6, 3, 5)];
// [ 1, 2, 3, 6, 4, 5 ] (4,5 to right)
```

### references

- [Array.prototype.copyWithin: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)
- [array-move: @sindresorhus](https://www.npmjs.com/package/array-move)

