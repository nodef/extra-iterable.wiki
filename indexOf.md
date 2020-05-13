Searches a value from left. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [indexOf], [lastIndexOf].

```javascript
iterable.search(x, v, [fn]);
// x:  an iterable
// v:  search value
// fn: compare function (a, b)
// --> index of value, -1 if not found
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 2, 5];
iterable.indexOf(x, 2);
// 1        ^

var x = [1, 2, 3, 2, 5];
iterable.indexOf(x, 2, 2);
// 3              ^
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [Array.prototype.indexOf: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)
