Breaks iterable considering indices as separator. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [split], [splitAt].<br>
> Similar: [cut], [split], [group].

<br>

```javascript
iterable.splitAt(x, is);
// x:  an iterable
// is: indices (sorted)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 2, 3, 5, 4, 4, 7];
[...iterable.splitAt(x, [1, 2, 5, 6])];
// [ [ 1 ], [ 3, 5 ], [ 7 ] ]

var x = [2, 4, 5, 6, 8];
[...iterable.splitAt(x, [0, 1, 3, 4])];
// [ [ 5 ] ]
```

<br>
<br>


## References

- [String.prototype.split: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split)
- [String.split: Java](https://docs.oracle.com/javase/7/docs/api/java/lang/String.html#split(java.lang.String))
- [String.Split: C#](https://docs.microsoft.com/en-us/dotnet/api/system.string.split?view=netcore-3.1)
- [explode: PHP](https://www.php.net/manual/en/function.explode.php)

[cut]: https://github.com/nodef/extra-iterable/wiki/cut
[split]: https://github.com/nodef/extra-iterable/wiki/split
[splitAt]: https://github.com/nodef/extra-iterable/wiki/splitAt
[group]: https://github.com/nodef/extra-iterable/wiki/group
[:running:]: https://npm.runkit.com/@extra-iterable/split-at
[:package:]: https://www.npmjs.com/package/@extra-iterable/split-at
[:moon:]: https://www.npmjs.com/package/@extra-iterable/split-at.min
[:ledger:]: https://unpkg.com/@extra-iterable/split-at/
[:vhs:]: https://asciinema.org/a/339831
