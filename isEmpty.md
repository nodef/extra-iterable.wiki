Counts the number of values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [isEmpty], [size].

```javascript
iterable.size(x, [i], [I]);
// x: an iterable
// i: start index (0)
// I: end index (end)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3];
iterable.isEmpty(x);
// false

var x = [];
iterable.isEmpty(x);
// true
```

### references

- [Data.List.null: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:null)
- [List.isEmpty: elm](https://package.elm-lang.org/packages/elm/core/latest/List#isEmpty)
- [Array.length: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length)
