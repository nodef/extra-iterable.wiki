Obtain values that cycle through an iterable.

> Similar: [repeat], [cycle], [rotate], [reverse].

<br>

```javascript
function cycle(x, i, n)
// x: an iterable
// i: start index [0]
// n: number of values [-1 ⇒ Inf]
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3];
[...xiterable.cycle(x, 0, 2)];
// → [1, 2]

[...xiterable.cycle(x, 0, 4)];
// → [1, 2, 3, 1]

[...xiterable.cycle(x, 1, 6)];
// → [2, 3, 1, 2, 3, 1]
```

<br>
<br>


## References

- [List-Extra.cycle: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#cycle)
- [Data.List.cycle: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:cycle)


[cycle]: https://github.com/nodef/extra-iterable/wiki/cycle
[rotate]: https://github.com/nodef/extra-iterable/wiki/rotate
[reverse]: https://github.com/nodef/extra-iterable/wiki/reverse
[repeat]: https://github.com/nodef/extra-iterable/wiki/repeat
