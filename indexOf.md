Find first index of a value.

> Alternatives: [indexOf], [lastIndexOf].<br>
> Similar: [search], [indexOf], [hasValue], [includes].

<br>

```javascript
function indexOf(x, v, i)
// x: an iterable
// v: search value
// i: start index [0]
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 2, 5];
xiterable.indexOf(x, 2);
// → 1      ^

var x = [1, 2, 3, 2, 5];
xiterable.indexOf(x, 2, 2);
// → 3            ^
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [Array.prototype.indexOf: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)


[lastIndexOf]: https://github.com/nodef/extra-iterable/wiki/lastIndexOf
[search]: https://github.com/nodef/extra-iterable/wiki/search
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[includes]: https://github.com/nodef/extra-iterable/wiki/includes
[indexOf]: https://github.com/nodef/extra-iterable/wiki/indexOf
