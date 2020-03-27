Searches a value from left.
> Alternatives: [left], [right], [all].

```javascript
array.search(x, v, [fn]);
// x:  an array
// v:  search value
// fn: compare function (a, b)
// --> index of value, -1 if not found
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 2, 5];
array.search(x, 2);
// 1        ^

var x = [1, -2, 3, 2, 5];
array.search(x, 2, (a, b) => Math.abs(a) - Math.abs(b));
// 1         ^
```

### references

- [array-binsearch: @krisselden](https://www.npmjs.com/package/array-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)
- [List-Extra.elemIndex(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)

[left]: https://github.com/nodef/extra-array/wiki/search
[right]: https://github.com/nodef/extra-array/wiki/searchRight
[all]: https://github.com/nodef/extra-array/wiki/searchAll
