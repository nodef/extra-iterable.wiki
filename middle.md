Gets values from middle. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [left], [middle], [right].

<br>

```javascript
iterable.middle(x, [i], [n]);
// x: an iterable
// i: start index (0)
// n: number of values (1)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3];
[...iterable.middle(x, 1, 1)];
// [ 2 ]

[...iterable.middle(x, 1, 2)];
// [ 2, 3 ]
```

<br>
<br>


## References

- [MID$: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Function/MID_.htm)
- [Strings.Mid: Visual Basic](https://docs.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.strings.mid?view=netframework-4.8)
- [Mid: Visual Basic for Applications](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/mid-function)

[left]: https://github.com/nodef/extra-iterable/wiki/left
[middle]: https://github.com/nodef/extra-iterable/wiki/middle
[right]: https://github.com/nodef/extra-iterable/wiki/right
[:running:]: https://npm.runkit.com/@extra-iterable/middle
[:package:]: https://www.npmjs.com/package/@extra-iterable/middle
[:moon:]: https://www.npmjs.com/package/@extra-iterable/middle.min
[:ledger:]: https://unpkg.com/@extra-iterable/middle/
[:vhs:]: https://asciinema.org/a/339794
