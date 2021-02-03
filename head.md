Get first value.

> Similar: [head], [tail], [init], [last].

<br>

```javascript
function head(x, vd?)
// x:  an iterable
// vd: default value
```

```javascript
const xiterable = require('extra-iterable');

xiterable.head([1, 2, 3]);
// → 1

xiterable.head([], -1);
// → -1
```

<br>
<br>


## References

- [Data.List.head: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:head)


[tail]: https://github.com/nodef/extra-iterable/wiki/tail
[init]: https://github.com/nodef/extra-iterable/wiki/init
[last]: https://github.com/nodef/extra-iterable/wiki/last
[head]: https://github.com/nodef/extra-iterable/wiki/head
