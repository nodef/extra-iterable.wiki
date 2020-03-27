Gets values except first.
> Similar: [head], [tail], [init], [last].

```javascript
array.tail(x);
// x: an array
```

```javascript
const array = require('extra-array');

array.tail([1, 2, 3]);
// [2, 3]

array.tail([1]);
// []
```

### references

- [Data.List.tail(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)

[head]: https://github.com/nodef/extra-array/wiki/head
[tail]: https://github.com/nodef/extra-array/wiki/tail
[init]: https://github.com/nodef/extra-array/wiki/init
[last]: https://github.com/nodef/extra-array/wiki/last
