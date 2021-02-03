Removes duplicate values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alterantives: [unique], [isUnique].<br>

<br>

```javascript
iterable.unique(x, [fc], [fm]);
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```
> :stopwatch: Compare function => O(n²).

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4, 2, 3];
[...iterable.unique(x)];
// [ 1, 2, 3, 4 ]

var x = [1, 2, 3, 4, -2, -3];
[...iterable.unique(x)];
// [ 1, 2, 3, 4, -2, -3 ]

[...iterable.unique(x, (a, b) => Math.abs(a) - Math.abs(b))];
// [ 1, 2, 3, 4 ]

[...iterable.unique(x, null, v => Math.abs(v))];
// [ 1, 2, 3, 4 ]
```

<br>
<br>


## References

- [Data.List.nub: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:nub)
- [List-Extra.unique: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#unique)
- [List-Extra.uniqueBy: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#uniqueBy)
- [_.uniq: lodash](https://lodash.com/docs/4.17.15#uniq)

[:running:]: https://npm.runkit.com/@extra-iterable/unique
[:package:]: https://www.npmjs.com/package/@extra-iterable/unique
[:moon:]: https://www.npmjs.com/package/@extra-iterable/unique.min
[:ledger:]: https://unpkg.com/@extra-iterable/unique/
[union]: https://github.com/nodef/extra-iterable/wiki/union
[intersection]: https://github.com/nodef/extra-iterable/wiki/intersection
[difference]: https://github.com/nodef/extra-iterable/wiki/difference
[unique]: https://github.com/nodef/extra-iterable/wiki/unique
[isUnique]: https://github.com/nodef/extra-iterable/wiki/isUnique
[isDisjoint]: https://github.com/nodef/extra-iterable/wiki/isDisjoint
[:vhs:]: https://asciinema.org/a/339840
