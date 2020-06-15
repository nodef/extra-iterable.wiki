Counts occurrences of values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [count], [countAs].<br>
> Similar: [count], [partition].

```javascript
iterable.countAs(x, [fn]);
// x:  an iterable
// fn: map function (v, i, x)
// --> Map {value => count}
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 1, 2, 2, 4];
iterable.countAs(x);
// Map(3) { 1 => 2, 2 => 2, 4 => 1 }

var x = [1, 2, 3, 4];
iterable.countAs(x, v => v % 2);
// Map(2) { 1 => 2, 0 => 2 }
```

### references

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[:ledger:]: https://unpkg.com/@extra-iterable/count-on/
[:running:]: https://npm.runkit.com/@extra-iterable/count-as
[:package:]: https://www.npmjs.com/package/@extra-iterable/count-as
[:moon:]: https://www.npmjs.com/package/@extra-iterable/count-as.min
[:ledger:]: https://unpkg.com/@extra-iterable/count-as/
[count]: https://github.com/nodef/extra-iterable/wiki/count
[countAs]: https://github.com/nodef/extra-iterable/wiki/countAs
[:vhs:]: https://asciinema.org/a/331920
[partition]: https://github.com/nodef/extra-iterable/wiki/partition
