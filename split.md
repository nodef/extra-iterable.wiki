Break iterable considering test as separator.

> Alternatives: [split], [splitAt].<br>
> Similar: [cut], [split], [group].

<br>

```javascript
function split(x, ft)
// x:  an iterable
// ft: test function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 2, 3, 5, 4, 4, 7];
[...xiterable.split(x, v => v % 2 === 0)];
// → [[1], [3, 5], [7]]

var x = [2, 4, 5, 6, 8];
[...xiterable.split(x, v => v % 2 === 0)];
// → [[5]]
```

<br>
<br>


## References

- [String.prototype.split: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split)
- [String.split: Java](https://docs.oracle.com/javase/7/docs/api/java/lang/String.html#xiterable.split(java.lang.String))
- [String.Split: C#](https://docs.microsoft.com/en-us/dotnet/api/system.string.split?view=netcore-3.1)
- [explode: PHP](https://www.php.net/manual/en/function.explode.php)


[split]: https://github.com/nodef/extra-iterable/wiki/split
[splitAt]: https://github.com/nodef/extra-iterable/wiki/splitAt
[group]: https://github.com/nodef/extra-iterable/wiki/group
[cut]: https://github.com/nodef/extra-iterable/wiki/cut
