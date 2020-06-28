Gets value at index. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [hasPath], [getPath].<br>
> Similar: [get], [set], [remove].

```javascript
iterable.get(x, i);
// x: an iterable
// i: index
```

```javascript
const iterable = require('extra-iterable');

var x = [[2, 4], 6, 8];
iterable.getPath(x, [1]);
// 6

iterable.getPath(x, [0, 1]);
// 4

iterable.getPath(x, [0, 1, 2]);
// undefined
```

### references

- [iterableList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/iterableList.html#get(int))

