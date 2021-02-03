Generates iterable from function application. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [from], [fromRange], [fromCall], [fromApply].

<br>

```javascript
iterable.fromApply([fm], v, [n]);
// fm: map function (v, i)
// v:  start value
// n:  number of values (-1 => Inf)
```

```javascript
const iterable = require("extra-iterable");

[...iterable.fromApply(v => v+2, 2, 4)];
// [ 2, 4, 6, 8 ]

[...iterable.fromApply(v => v*2, 2, 4)];
// [ 2, 4, 8, 16 ]
```

<br>
<br>


## References

- [Data.List.iterate: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:iterate)

[:running:]: https://npm.runkit.com/@extra-iterable/from-apply
[:package:]: https://www.npmjs.com/package/@extra-iterable/from-apply
[:moon:]: https://www.npmjs.com/package/@extra-iterable/from-apply.min
[:ledger:]: https://unpkg.com/@extra-iterable/from-apply/
[from]: https://github.com/nodef/extra-iterable/wiki/from
[fromRange]: https://github.com/nodef/extra-iterable/wiki/fromRange
[fromApply]: https://github.com/nodef/extra-iterable/wiki/fromApply
[:vhs:]: https://asciinema.org/a/339751
