Get values from middle.

> Similar: [left], [middle], [right].

<br>

```javascript
function middle(x, i, n)
// x: an iterable
// i: start index
// n: number of values [1]
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3];
[...xiterable.middle(x, 1, 1)];
// → [2]

[...xiterable.middle(x, 1, 2)];
// → [2, 3]
```

<br>
<br>


## References

- [MID$: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Function/MID_.htm)
- [Strings.Mid: Visual Basic](https://docs.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.strings.mid?view=netframework-4.8)
- [Mid: Visual Basic for Applications](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/mid-function)


[middle]: https://github.com/nodef/extra-iterable/wiki/middle
[right]: https://github.com/nodef/extra-iterable/wiki/right
[left]: https://github.com/nodef/extra-iterable/wiki/left
