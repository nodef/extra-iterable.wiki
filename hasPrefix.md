Check if iterable starts with a prefix.

> Alternatives: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPath].

<br>

```javascript
function hasPrefix(x, y, fc, fm)
// x:  an iterable
// y:  search prefix
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
xiterable.hasPrefix(x, [1, 2]);
// → true

xiterable.hasPrefix(x, [-1, -2]);
// → false

xiterable.hasPrefix(x, [-1, -2], (a, b) => Math.abs(a) - Math.abs(b));
// → true

xiterable.hasPrefix(x, [-1, -2], null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Data.List.isPrefixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isPrefixOf)
- [List-Extra.isPrefixOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isPrefixOf)
- [String.prototype.startsWith: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/startsWith)
- [starts-with: @oprogramador](https://www.npmjs.com/package/starts-with)


[hasPrefix]: https://github.com/nodef/extra-iterable/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-iterable/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-iterable/wiki/hasSubsequence
[hasPath]: https://github.com/nodef/extra-iterable/wiki/hasPath
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
