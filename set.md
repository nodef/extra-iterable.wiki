Sets value at index (+ve, -ve).
> Alternatives: [default], [update].

```javascript
iterable.set(x, i, v);
// x: an iterable
// i: index (-ve: from right)
// v: value
// --> set iterable
```

```javascript
const iterable = require('extra-iterable');

var x = [2, 4, 6, 8];
iterable.set(x, 1, -4);
// [2, -4, 6, 8]

iterable.set(x, -1, -8);
// [2, 4, 6, -8]
```

### references

- [List.set(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))
- [List-Extra.updateAt(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)

[default]: https://github.com/nodef/extra-iterable/wiki/set
[update]: https://github.com/nodef/extra-iterable/wiki/set$
