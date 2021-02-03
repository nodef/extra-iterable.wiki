Get values at indices.

> Alternatives: [get], [getAll].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
function getAll(x, is)
// x:  an iterable
// is: indices (sorted)
```

```javascript
const xiterable = require('extra-iterable');

var x = [2, 4, 6, 8];
[...xiterable.getAll(x, [1, 2])];
// → [4, 6]

[...xiterable.getAll(x, [1, 3])];
// → [4, 8]
```

<br>
<br>


## References

- [ist.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ist.html#xiterable.get(int))


[getAll]: https://github.com/nodef/extra-iterable/wiki/getAll
[set]: https://github.com/nodef/extra-iterable/wiki/set
[remove]: https://github.com/nodef/extra-iterable/wiki/remove
[get]: https://github.com/nodef/extra-iterable/wiki/get
