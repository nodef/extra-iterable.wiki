Finds leftmost value passing the test.
> Alternatives: [left], [right], [all].

```javascript
array.find(x, fn, [ths]);
// x:   an array
// fn:  test function (v, i, x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.find(x, v => v % 2 == 0);
// 2              ^

var x = [1, 2, 3, 4, 5];
array.find(x, v => v % 2 == 1);
// 1                 ^
```

### references

- [Data.List.findIndices(): Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:findIndices)
- [List-Extra.findIndices(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#findIndices)

[left]: https://github.com/nodef/extra-array/wiki/find
[right]: https://github.com/nodef/extra-array/wiki/findRight
[all]: https://github.com/nodef/extra-array/wiki/filter
