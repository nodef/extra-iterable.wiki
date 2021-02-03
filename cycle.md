Gives values that cycle through an iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [repeat], [cycle], [rotate], [reverse].

<br>

```javascript
iterable.cycle(x, [i], [n]);
// x: an iterable
// i: start index (0)
// n: number of values (-1 => Inf)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3];
[...iterable.cycle(x, 0, 2)];
// [ 1, 2 ]

[...iterable.cycle(x, 0, 4)];
// [ 1, 2, 3, 1 ]

[...iterable.cycle(x, 1, 6)];
// [ 2, 3, 1, 2, 3, 1 ]
```

<br>
<br>


## References

- [List-Extra.cycle: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#cycle)
- [Data.List.cycle: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:cycle)

[:running:]: https://npm.runkit.com/@extra-iterable/cycle
[:package:]: https://www.npmjs.com/package/@extra-iterable/cycle
[:moon:]: https://www.npmjs.com/package/@extra-iterable/cycle.min
[:ledger:]: https://unpkg.com/@extra-iterable/cycle/
[repeat]: https://github.com/nodef/extra-iterable/wiki/repeat
[cycle]: https://github.com/nodef/extra-iterable/wiki/cycle
[rotate]: https://github.com/nodef/extra-iterable/wiki/rotate
[reverse]: https://github.com/nodef/extra-iterable/wiki/reverse
[:vhs:]: https://asciinema.org/a/339734
