Keep similar values together and in order.

> Similar: [cut], [split], [group].

<br>

```javascript
function group(x, fc, fm)
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 2, -2, -2, 4];
[...xiterable.group(x)];
// → [[1], [2, 2], [-2, -2], [4]]

[...xiterable.group(x, (a, b) => Math.abs(a) - Math.abs(b))];
// → [[1], [2, 2, -2, -2], [4]]

[...xiterable.group(x, null, v => Math.abs(v))];
// → [[1], [2, 2, -2, -2], [4]]
```

<br>
<br>


## References

- [Data.List.groupBy: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:groupBy)
- [List-Extra.group: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#group)
- [List-Extra.groupWhile: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#groupWhile)


[cut]: https://github.com/nodef/extra-iterable/wiki/cut
[split]: https://github.com/nodef/extra-iterable/wiki/split
[group]: https://github.com/nodef/extra-iterable/wiki/group
