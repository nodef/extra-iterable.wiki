Get values except first.

> Similar: [head], [tail], [init], [last].

<br>

```javascript
function tail(x)
// x: an iterable
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3];
[...xiterable.tail(x)];
// → [2, 3]

var x = [1];
[...xiterable.tail(x)];
// → []
```

<br>
<br>


## References

- [Data.List.tail: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
- [_.tail: lodash](https://lodash.com/docs/4.17.15#tail)


[tail]: https://github.com/nodef/extra-iterable/wiki/tail
[init]: https://github.com/nodef/extra-iterable/wiki/init
[last]: https://github.com/nodef/extra-iterable/wiki/last
[head]: https://github.com/nodef/extra-iterable/wiki/head
