Gets values from left. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [left], [middle], [right].

<br>

```javascript
iterable.left(x, [n]);
// x: an iterable
// n: number of values (1)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3];
[...iterable.left(x, 1)];
// [ 1 ]

[...iterable.left(x, 2)];
// [ 1, 2 ]
```

<br>
<br>


## References

- [LEFT$: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Function/LEFT_.htm)
- [Strings.Left: Visual Basic](https://docs.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.strings.left?view=netframework-4.8)
- [Left: Visual Basic for Applications](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/left-function)
- [Data.List.init: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:init)

[left]: https://github.com/nodef/extra-iterable/wiki/left
[middle]: https://github.com/nodef/extra-iterable/wiki/middle
[right]: https://github.com/nodef/extra-iterable/wiki/right
[:running:]: https://npm.runkit.com/@extra-iterable/left
[:package:]: https://www.npmjs.com/package/@extra-iterable/left
[:moon:]: https://www.npmjs.com/package/@extra-iterable/left.min
[:ledger:]: https://unpkg.com/@extra-iterable/left/
[:vhs:]: https://asciinema.org/a/339788
