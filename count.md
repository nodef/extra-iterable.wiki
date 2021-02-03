Counts values which satisfy a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [count], [countAs].<br>
> Similar: [count], [partition].

<br>

```javascript
iterable.count(x, ft);
// x:  an iterable
// ft: test function (v, i, x)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 1, 2, 2, 4];
iterable.count(x, v => v % 2 === 1);
// 2

iterable.count(x, v => v % 2 === 0);
// 3
```

<br>
<br>


## References

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[:running:]: https://npm.runkit.com/@extra-iterable/count
[:package:]: https://www.npmjs.com/package/@extra-iterable/count
[:moon:]: https://www.npmjs.com/package/@extra-iterable/count.min
[:ledger:]: https://unpkg.com/@extra-iterable/count/
[count]: https://github.com/nodef/extra-iterable/wiki/count
[countAs]: https://github.com/nodef/extra-iterable/wiki/countAs
[partition]: https://github.com/nodef/extra-iterable/wiki/partition
[:vhs:]: https://asciinema.org/a/339728
