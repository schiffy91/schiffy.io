# Migrate to btrc's restructured standard library (Wave 10)

## What changed

The three generator sources went through btrc's migration codemod (`python3 -m src.devex.migrate`). Only imports changed:

| Before | After |
| --- | --- |
| `Library.FileSystem` | `Library.System.FileSystem` |
| `Library.Console` | `Library.System.Terminal.Console` |
| `Library.HTTP.HTTPUrl` | `Library.Net.HTTP.HTTPUrl` |
| `Library.Image.JPEG` | `Library.Media.Image.JPEG` |
| `Library.Bytes`, `Library.Vector` | removed, the Core prelude imports them |

No call site needed a change by hand. `generator/btrc.toml` is unchanged.

## What was checked

Both programs transpile with no diagnostics through the Python reference compiler of the new btrc tree (btrc `a299d644c`, on macOS aarch64):

```sh
python3 -m src.compiler.python.main generator/Gallery.btrc -o out.c
python3 -m src.compiler.python.main generator/Previews.btrc -o out.c
```

That run type-checks every stdlib call the generator makes (`FileSystem.inspectExact`, `Directory.entries`, `JPEGHeader.inspect`, `JPEGPhoto.thumbnail`, `HTTPUrl.encode`), so each of them still exists with the same shape.

## What was not checked

- The generated C was not compiled, and neither program was run, because the flake still builds against the old btrc.
- The `published-page` check was not run, so it is unproven that the new stdlib regenerates `docs/index.html` byte for byte.
- Nothing here is specific to Linux.

## Remaining steps

1. Bump the `btrc` flake input to the revision that lands the restructured stdlib (`nix flake update btrc`) and commit `flake.lock`.
2. Run `nix flake check`. Its `published-page` check rebuilds the page and diffs it against `docs/index.html`.
3. Run `nix run` and confirm `git status` stays clean. Run `nix run .#previews` once to confirm no preview is rewritten.

## Merge order

None. No other repository takes this one as an input.
