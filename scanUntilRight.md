Scan from right, until a test passes.

> Alternatives: [scanWhile], [scanWhileRight], [scanUntil], [scanUntilRight].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
function scanUntilRight(x, ft)
// x:  an iterable
// ft: test function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 1, 2, 2, 3, 3, 4, 4];
xiterable.scanUntilRight(x, v => v % 3 === 0);
// → 6                     ^

xiterable.scanUntilRight(x, v => v % 2 === 0);
// → 8                          ^

xiterable.scanUntilRight(x, v => v % 6 === 0);
// → 0  ^
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [binsearch: @krisselden](https://www.npmjs.com/package/binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)


[scanWhile]: https://github.com/nodef/extra-iterable/wiki/scanWhile
[scanWhileRight]: https://github.com/nodef/extra-iterable/wiki/scanWhileRight
[scanUntil]: https://github.com/nodef/extra-iterable/wiki/scanUntil
[scanUntilRight]: https://github.com/nodef/extra-iterable/wiki/scanUntilRight
[find]: https://github.com/nodef/extra-iterable/wiki/find
[search]: https://github.com/nodef/extra-iterable/wiki/search
