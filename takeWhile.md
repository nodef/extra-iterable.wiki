Gets part of an iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [take], [takeWhile].<br>
> Similar: [take], [drop].

```javascript
iterable.slice(x, [i], [I]);
// x: an iterable
// i: start index (-ve: from right) (0)
// I: end index (-ve: from right) (end)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...iterable.takeWhile(x, v => v < 3)];
// [ 1, 2 ]

[...iterable.takeWhile(x, v => v < 4)];
// [ 1, 2, 3 ]
```

### references

- [Data.List.takeWhile: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:takeWhile)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
