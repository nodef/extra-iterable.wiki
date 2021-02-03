Checks if nested iterable has a path. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPath].<br>
> Similar: [hasPath], [getPath].

<br>

```javascript
iterable.hasPath(x, p);
// x: a nested iterable
// p: path
```

```javascript
const iterable = require("extra-iterable");

var x = [[2, 4], 6, 8];
iterable.hasPath(x, [1]);
// true

iterable.hasPath(x, [0, 1]);
// true

iterable.hasPath(x, [0, 1, 2]);
// false
```

<br>
<br>


## References

- [iterableList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/iterableList.html#get(int))

[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[hasPrefix]: https://github.com/nodef/extra-iterable/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-iterable/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-iterable/wiki/hasSubsequence
[hasPath]: https://github.com/nodef/extra-iterable/wiki/hasPath
[getPath]: https://github.com/nodef/extra-iterable/wiki/getPath
[:running:]: https://npm.runkit.com/@extra-iterable/has-path
[:vhs:]: https://asciinema.org/a/343834
[:package:]: https://www.npmjs.com/package/@extra-iterable/has-path
[:moon:]: https://www.npmjs.com/package/@extra-iterable/has-path.min
[:ledger:]: https://unpkg.com/@extra-iterable/has-path/
