Find index of last value passing a test.

> Alternatives: [search], [searchRight], [searchAll].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
function searchRight(x, ft)
// x:  an iterable
// ft: test function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
xiterable.searchRight(x, v => v % 2 == 0);
// → 3            ^

xiterable.searchRight(x, v => v % 2 == 1);
// → 4               ^
```

<br>
<br>


## References

- [Data.List.findIndex: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:findIndex)
- [List-Extra.findIndex: elm](hhttps://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#findIndex)


[search]: https://github.com/nodef/extra-iterable/wiki/search
[searchRight]: https://github.com/nodef/extra-iterable/wiki/searchRight
[searchAll]: https://github.com/nodef/extra-iterable/wiki/searchAll
[find]: https://github.com/nodef/extra-iterable/wiki/find
