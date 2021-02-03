Find indices of a value.

> Alternatives: [searchValue], [searchValueRight], [searchValueAll].<br>
> Similar: [values], [hasValue], [searchValue].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
function searchValueAll(x, v, fc, fm)
// x:  an iterable
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 2, 5];
[...xiterable.searchValueAll(x, 2)];
// → [1, 3] ^     ^

var x = [1, 2, 3, -2, 5];
[...xiterable.searchValueAll(x, 2, (a, b) => Math.abs(a) - Math.abs(b))];
// → [1, 3] ^      ^

[...xiterable.searchValueAll(x, 2, null, v => Math.abs(v))];
// → [1, 3] ^      ^
```

<br>
<br>


## References

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [binsearch: @krisselden](https://www.npmjs.com/package/binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)


[searchValue]: https://github.com/nodef/extra-iterable/wiki/searchValue
[searchValueRight]: https://github.com/nodef/extra-iterable/wiki/searchValueRight
[searchValueAll]: https://github.com/nodef/extra-iterable/wiki/searchValueAll
[find]: https://github.com/nodef/extra-iterable/wiki/find
[values]: https://github.com/nodef/extra-iterable/wiki/values
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[search]: https://github.com/nodef/extra-iterable/wiki/search
