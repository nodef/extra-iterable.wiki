Get values except last.

> Similar: [head], [tail], [init], [last].

<br>

```javascript
function init(x)
// x: an iterable
```

```javascript
const xiterable = require('extra-iterable');

[...xiterable.init([1, 2, 3])];
// → [1, 2]

[...xiterable.init([1])];
// → []
```

<br>
<br>


## References

- [Data.List.init: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:init)


[tail]: https://github.com/nodef/extra-iterable/wiki/tail
[init]: https://github.com/nodef/extra-iterable/wiki/init
[last]: https://github.com/nodef/extra-iterable/wiki/last
[head]: https://github.com/nodef/extra-iterable/wiki/head
