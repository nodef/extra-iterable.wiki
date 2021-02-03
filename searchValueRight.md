Find last index of a value.

> Alternatives: [searchValue], [searchValueRight], [searchValueAll].<br>
> Similar: [values], [hasValue], [searchValue].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
function searchValueRight(x, v, fc, fm)
// x:  an iterable
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 2, 5];
xiterable.searchValueRight(x, 2);
// → 3            ^

var x = [1, 2, 3, -2, 5];
xiterable.searchValueRight(x, 2, (a, b) => Math.abs(a) - Math.abs(b));
// → 3             ^

xiterable.searchValueRight(x, 2, null, v => Math.abs(v));
// → 3             ^
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [binsearch: @krisselden](https://www.npmjs.com/package/binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)


[searchValue]: https://github.com/nodef/extra-iterable/wiki/searchValue
[searchValueRight]: https://github.com/nodef/extra-iterable/wiki/searchValueRight
[searchValueAll]: https://github.com/nodef/extra-iterable/wiki/searchValueAll
[find]: https://github.com/nodef/extra-iterable/wiki/find
[values]: https://github.com/nodef/extra-iterable/wiki/values
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[search]: https://github.com/nodef/extra-iterable/wiki/search
