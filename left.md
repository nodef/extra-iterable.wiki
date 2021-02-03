Get values from left.

> Similar: [left], [middle], [right].

<br>

```javascript
function left(x, n)
// x: an iterable
// n: number of values
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3];
[...xiterable.left(x, 1)];
// → [1]

[...xiterable.left(x, 2)];
// → [1, 2]
```

<br>
<br>


## References

- [LEFT$: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Function/LEFT_.htm)
- [Strings.Left: Visual Basic](https://docs.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.strings.left?view=netframework-4.8)
- [Left: Visual Basic for Applications](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/left-function)
- [Data.List.init: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:init)


[middle]: https://github.com/nodef/extra-iterable/wiki/middle
[right]: https://github.com/nodef/extra-iterable/wiki/right
[left]: https://github.com/nodef/extra-iterable/wiki/left
