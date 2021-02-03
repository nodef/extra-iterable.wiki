Get last value.

> Similar: [head], [tail], [init], [last].

<br>

```javascript
function last(x, vd?)
// x:  an iterable
// vd: default value
```

```javascript
const xiterable = require('extra-iterable');

xiterable.last([1, 2, 3]);
// → 3

xiterable.last([], -1);
// → -1
```

<br>
<br>


## References

- [Data.List.last: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:last)


[tail]: https://github.com/nodef/extra-iterable/wiki/tail
[init]: https://github.com/nodef/extra-iterable/wiki/init
[last]: https://github.com/nodef/extra-iterable/wiki/last
[head]: https://github.com/nodef/extra-iterable/wiki/head
