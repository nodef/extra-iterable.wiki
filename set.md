Set value at index.

> Similar: [get], [set], [remove].

<br>

```javascript
function set(x, i, v)
// x: an iterable
// i: index
// v: value
```

```javascript
const xiterable = require('extra-iterable');

var x = [2, 4, 6, 8];
[...xiterable.set(x, 1, 40)];
// → [2, 40, 6, 8]

[...xiterable.set(x, 3, 80)];
// → [2, 4, 6, 80]
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#xiterable.set(int,%20E))


[set]: https://github.com/nodef/extra-iterable/wiki/set
[remove]: https://github.com/nodef/extra-iterable/wiki/remove
[get]: https://github.com/nodef/extra-iterable/wiki/get
