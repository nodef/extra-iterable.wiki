Check if nested iterable has a path.

> Alternatives: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPath].<br>
> Similar: [hasPath], [getPath].

<br>

```javascript
function hasPath(x, p)
// x: a nested iterable
// p: path
```

```javascript
const xiterable = require('extra-iterable');

var x = [[2, 4], 6, 8];
xiterable.hasPath(x, [1]);
// → true

xiterable.hasPath(x, [0, 1]);
// → true

xiterable.hasPath(x, [0, 1, 2]);
// → false
```

<br>
<br>


## References

- [ist.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ist.html#xiterable.get(int))


[hasPrefix]: https://github.com/nodef/extra-iterable/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-iterable/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-iterable/wiki/hasSubsequence
[hasPath]: https://github.com/nodef/extra-iterable/wiki/hasPath
[getPath]: https://github.com/nodef/extra-iterable/wiki/getPath
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
