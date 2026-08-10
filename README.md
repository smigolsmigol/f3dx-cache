# f3dx-cache (archived)

This repository is frozen. The maintained cache and replay implementation moved to
[`f3dx`](https://github.com/smigolsmigol/f3dx) in April 2026.

New code should install and import the maintained package:

```bash
pip install "f3dx[cache]"
```

```python
from f3dx.cache import Cache, diff, read_jsonl
```

## Migration

| Deprecated | Maintained |
|---|---|
| `pip install f3dx-cache` | `pip install "f3dx[cache]"` |
| `from f3dx_cache import Cache` | `from f3dx.cache import Cache` |
| `from f3dx_cache import diff` | `from f3dx.cache import diff` |
| `from f3dx_cache import read_jsonl` | `from f3dx.cache import read_jsonl` |

`f3dx-cache==0.0.4` remains a compatibility shim on PyPI. It depends on the `f3dx` 0.0.x line,
emits `DeprecationWarning`, and re-exports the three names above. Existing deployments can pin that
version while they migrate. Verify current package availability on
[PyPI](https://pypi.org/project/f3dx-cache/) rather than relying on a dated removal schedule.

The compatibility package also retains its existing pytest plugin entry point. New test code should
use the maintained `f3dx.cache` API directly.

## Support

Open new runtime issues and changes in
[`smigolsmigol/f3dx`](https://github.com/smigolsmigol/f3dx). This repository is retained for source
history and migration context only.

MIT licensed.
