Check if iterable ends with a suffix.

> Alternatives: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPath].

<br>

```javascript
function hasSuffix(x, y, fc, fm)
// x:  an iterable
// y:  seach suffix
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
xiterable.hasSuffix(x, [3, 4]);
// → true

xiterable.hasSuffix(x, [-3, -4]);
// → false

xiterable.hasSuffix(x, [-3, -4], (a, b) => Math.abs(a) - Math.abs(b));
// → true

xiterable.hasSuffix(x, [-3, -4], null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Data.List.isSuffixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSuffixOf)
- [List-Extra.isSuffixOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSuffixOf)
- [String.prototype.endsWith: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/endsWith)
- [ends-with: @jonschlinkert](https://www.npmjs.com/package/ends-with)


[hasPrefix]: https://github.com/nodef/extra-iterable/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-iterable/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-iterable/wiki/hasSubsequence
[hasPath]: https://github.com/nodef/extra-iterable/wiki/hasPath
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
