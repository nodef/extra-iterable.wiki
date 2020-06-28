Gets value at index. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPath].<br>
> Similar: [hasPath], [getPath].

```javascript
iterable.get(x, i);
// x: an iterable
// i: index
```

```javascript
const iterable = require('extra-iterable');

var x = [[2, 4], 6, 8];
iterable.hasPath(x, [1]);
// true

iterable.hasPath(x, [0, 1]);
// true

iterable.hasPath(x, [0, 1, 2]);
// false
```

### references

- [iterableList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/iterableList.html#get(int))

