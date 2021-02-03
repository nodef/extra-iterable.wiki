Get values from right.

> Similar: [left], [middle], [right].

<br>

```javascript
function right(x, n)
// x: an iterable
// n: number of values
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3];
[...xiterable.right(x, 1)];
// → [3]

[...xiterable.right(x, 2)];
// → [2, 3]
```

<br>
<br>


## References

- [RIGHT$: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Function/RIGHT_.htm)
- [Strings.Right: Visual Basic](https://docs.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.strings.right?view=netframework-4.8)
- [Right: Visual Basic for Applications](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/right-function)
- [Data.List.tail: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)


[middle]: https://github.com/nodef/extra-iterable/wiki/middle
[right]: https://github.com/nodef/extra-iterable/wiki/right
[left]: https://github.com/nodef/extra-iterable/wiki/left
