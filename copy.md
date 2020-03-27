Copies part of iterable to another.
> Alternatives: [default], [update].<br>
> Similar: [within], [another].

```javascript
iterable.copy(x, y, [j], [i], [I]);
// x: target iterable
// y: source iterable
// j: write index (0)
// i: read start index (0)
// I: read end index (x.length)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
var y = [10, 20, 30];
iterable.copy(x, y);
// [10, 20, 30, 4, 5]

iterable.copy(x, y, 1);
// [1, 10, 20, 30, 5]

iterable.copy(x, y, 1, 1);
// [1, 20, 30, 4, 5]

iterable.copy(x, y, 1, 1, 2);
// [1, 20, 3, 4, 5]
```

### references

- [Collections.copy(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#copy(java.util.List,%20java.util.List))
- [iterable.prototype.copyWithin(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/iterable/copyWithin)

[default]: https://github.com/nodef/extra-iterable/wiki/copy
[update]: https://github.com/nodef/extra-iterable/wiki/copy$
[within]: https://github.com/nodef/extra-iterable/wiki/copyWithin
[another]: https://github.com/nodef/extra-iterable/wiki/copy
