Find last value passing a test.

> Alternatives: [find], [findRight], [findAll].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
function findRight(x, ft)
// x:  an iterable
// ft: test function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
xiterable.findRight(x, v => v % 2 == 0);
// → 4            ^

xiterable.findRight(x, v => v % 2 == 1);
// → 5               ^
```

<br>
<br>


## References

- [Data.List.find: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)


[findRight]: https://github.com/nodef/extra-iterable/wiki/findRight
[findAll]: https://github.com/nodef/extra-iterable/wiki/findAll
[search]: https://github.com/nodef/extra-iterable/wiki/search
[find]: https://github.com/nodef/extra-iterable/wiki/find
