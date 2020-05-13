Searches a value from right. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [left], [right], [all].

```javascript
iterable.searchRight(x, v, [fn]);
// x:  an iterable
// v:  search value
// fn: compare function (a, b)
// --> index of value, -1 if not found
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 2, 5];
iterable.lastIndexOf(x, 2);
// 3              ^

var x = [1, 2, 3, 2, 5];
iterable.lastIndexOf(x, 2, 2);
// 1        ^
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [Array.prototype.indexOf: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)
