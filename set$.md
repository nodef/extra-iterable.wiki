Sets value at index (+ve, -ve).
> Alternatives: [default], [update].

```javascript
array.set$(x, i, v);
// x: an array (updated)
// i: index (-ve: from right)
// v: value
// --> x
```

```javascript
const array = require('extra-array');

var x = [2, 4, 6, 8];
array.set$(x, 1, -4);
// [2, -4, 6, 8]

x;
// [2, -4, 6, 8]

var x = [2, 4, 6, 8];
array.set$(x, -1, -8);
// [2, 4, 6, -8]
```

### references

- [List.set(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))
- [List-Extra.updateAt(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)

[default]: https://github.com/nodef/extra-array/wiki/set
[update]: https://github.com/nodef/extra-array/wiki/set$
