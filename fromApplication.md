Generate iterable from repeated function application.

> Alternatives: [from], [fromIterator], [fromRange], [fromInvocation], [fromApplication].

<br>

```javascript
function fromApplication(fm, v)
// fm: map function (v, i)
// v:  start value
```

```javascript
const xiterable = require('extra-iterable');

[...xiterable.fromApplication(v => v+2, 2, 4)];
// → [2, 4, 6, 8]

[...xiterable.fromApplication(v => v*2, 2, 4)];
// → [2, 4, 8, 16]
```

<br>
<br>


## References

- [Data.List.iterate: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:iterate)


[from]: https://github.com/nodef/extra-iterable/wiki/from
[fromIterator]: https://github.com/nodef/extra-iterable/wiki/fromIterator
[fromRange]: https://github.com/nodef/extra-iterable/wiki/fromRange
[fromInvocation]: https://github.com/nodef/extra-iterable/wiki/fromInvocation
[fromApplication]: https://github.com/nodef/extra-iterable/wiki/fromApplication
