Get value at path in a nested iterable.

> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [hasPath], [getPath].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
function getPath(x, p)
// x: a nested iterable
// p: path
```

```javascript
const xiterable = require('extra-iterable');

var x = [[2, 4], 6, 8];
xiterable.getPath(x, [1]);
// → 6

xiterable.getPath(x, [0, 1]);
// → 4

xiterable.getPath(x, [0, 1, 2]);
// → undefined
```

<br>
<br>


## References

- [ist.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ist.html#xiterable.get(int))


[getAll]: https://github.com/nodef/extra-iterable/wiki/getAll
[getPath]: https://github.com/nodef/extra-iterable/wiki/getPath
[hasPath]: https://github.com/nodef/extra-iterable/wiki/hasPath
[set]: https://github.com/nodef/extra-iterable/wiki/set
[remove]: https://github.com/nodef/extra-iterable/wiki/remove
[get]: https://github.com/nodef/extra-iterable/wiki/get
