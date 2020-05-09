Calls a function for each value. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
iterable.forEach(x, fn, [ths]);
// x:   an iterable
// fn:  called function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3, -4];
iterable.forEach(x, v => console.log(v));
// 1
// 2
// -3
// -4
```

### references

- [Math.max(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)

[some]: https://github.com/nodef/extra-iterable/wiki/some
[every]: https://github.com/nodef/extra-iterable/wiki/every
[:running:]: https://npm.runkit.com/@extra-iterable/for-each
[:vhs:]: https://asciinema.org/a/AZnUE3H8MpsD30idAadBZHUfc
[:package:]: https://www.npmjs.com/package/@extra-iterable/for-each
[:moon:]: https://www.npmjs.com/package/@extra-iterable/for-each.min
