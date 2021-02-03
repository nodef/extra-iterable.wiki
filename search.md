Find index of first value passing a test.

> Alternatives: [search], [searchRight], [searchAll].<br>
> Similar: [search], [searchValue], [searchInfix], [searchSubsequence].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
function search(x, ft)
// x:  an iterable
// ft: test function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
xiterable.search(x, v => v % 2 == 0);
// → 1      ^

xiterable.search(x, v => v % 2 == 1);
// → 0   ^
```

<br>
<br>


## References

- [Data.List.findIndex: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:findIndex)
- [List-Extra.findIndex: elm](hhttps://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#findIndex)


[search]: https://github.com/nodef/extra-iterable/wiki/search
[searchRight]: https://github.com/nodef/extra-iterable/wiki/searchRight
[searchAll]: https://github.com/nodef/extra-iterable/wiki/searchAll
[searchValue]: https://github.com/nodef/extra-iterable/wiki/searchValue
[searchInfix]: https://github.com/nodef/extra-iterable/wiki/searchInfix
[searchSubsequence]: https://github.com/nodef/extra-iterable/wiki/searchSubsequence
[find]: https://github.com/nodef/extra-iterable/wiki/find
