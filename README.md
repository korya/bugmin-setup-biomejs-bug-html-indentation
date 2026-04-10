# Biome bug: `lint --write` / `check --write` mis-indents inline `<script>` content in HTML

## Summary

When an HTML file contains a `<script>` block whose body has a `//` line comment
followed by a code line, running `biome lint --write` or `biome check --write`
silently re-indents the code line that follows the comment, adding 6 extra
spaces every run. The transformation is **not idempotent** — re-running the
command keeps adding 6 more spaces each time.

No diagnostic is printed; the only output is `Fixed 1 file.` Running `biome
lint` / `biome check` (without `--write`) reports nothing. Running `biome format
--write` does not touch the file (HTML formatter is disabled by default).

## Versions

- `@biomejs/biome` **2.4.11**
- Reproduced on macOS 14 (Darwin 24.6.0)

## Reproduction

```sh
yarn install        # or: npm install
yarn repro          # runs `biome check --write index.html` and shows the diff
```

Or manually:

```sh
yarn biome check --write index.html
git diff index.html
```

### Expected

No changes are made to `index.html`. There are no lint errors and no formatter
fixes (HTML formatter is disabled by default in Biome 2.x, and the input is
already valid).

### Actual

`index.html` is modified: the `foo();` line inside `<script>` gains 6 extra
leading spaces. Each subsequent run adds another 6 spaces (so the diff
amplifies on every invocation).

```diff
   <script>
     // a comment
-      foo();
+            foo();
   </script>
```

## Minimum repro inputs

`biome.json` is the empty object `{}` — the bug reproduces with **no
configuration at all**, so it is not caused by any user-set rule, formatter
option, or override.

`index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <script>
      // a comment
      foo();
    </script>
  </head>
</html>
```

## Required ingredients

All of the following are required to trigger the bug:

1. The file extension is `.html`.
2. The file contains a `<script>` element with **inline** body content (no
   `src=`).
3. The script body contains at least one `//` line comment.
4. The script body contains at least one non-comment line **after** the
   comment.
5. The command is `biome lint --write` or `biome check --write`. Plain
   `biome lint` / `biome check` (no `--write`) does **not** report a
   diagnostic, and `biome format --write` does **not** touch HTML files.

Removing the `//` comment makes the bug disappear. Removing the code line after
the comment makes the bug disappear.

## Workaround

Exclude HTML files from Biome entirely via `files.includes`:

```json
{
  "files": {
    "includes": ["**", "!**/*.html"]
  }
}
```

Disabling the linter, formatter, or assist for HTML in an `overrides` block
**individually** does *not* prevent the bug — only excluding the file from
processing entirely (or disabling all three at once in an override) works.
This strongly suggests the offending transformation is happening outside the
documented linter/formatter/assist surface — likely the embedded-language
formatter that re-formats `<script>` content even when `html.formatter.enabled`
is `false`.
