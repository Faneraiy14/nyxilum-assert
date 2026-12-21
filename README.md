# nyxilum-assert

*[Українською](README.uk.md)*

A small assertion library for tests written in
[NyxilumLang](https://github.com/Faneraiy14/NyxilumLang).

Part of [Nyxilum](https://github.com/Faneraiy14/portfolio/blob/main/NYXILUM.md), my personal software brand.

## Why

The language's own tests (`tests/*.nx` in the NyxilumLang repo) are still
written by hand — every file rolls its own
`if x == y { print("ok") } else { print("FAIL") }`. `nyxilum-assert` pulls
that pattern out into functions that keep their own pass/fail counts and
print a readable summary.

## Install

```bash
nx install Faneraiy14/nyxilum-assert
```

Pulls the repo into `nx_modules/nyxilum-assert/` (requires `nx` —
[NyxilumNode](https://github.com/Faneraiy14/NyxilumNode)).

## Usage

```nx
import "nyxilum-assert"

func main() {
    var t = newTest("my check")

    t.assertEqual(2 + 2, 4, "addition")
    t.assertNotEqual(5, 6, "different values")
    t.assertTrue(len([1, 2, 3]) == 3, "array length")
    t.assertFalse(1 > 3, "false condition")
    t.assertNull(mapGet(newMap(), "missing"), "missing map key")
    t.assertArrayEqual([1, 2, 3], [1, 2, 3], "equal arrays")

    t.summary()
}

main()
```

Output:

```
=== my check ===
  ✓ addition
  ✓ different values
  ✓ array length
  ✓ false condition
  ✓ missing map key
  ✓ equal arrays

my check: 6/6 пройдено
Усі перевірки пройдено.
```

Only the labels you pass in (like `"addition"`) are yours to choose — the
library's own status text (`✓`/`✗`, the summary line, `expected`/`got`)
is hardcoded in Ukrainian and prints that way no matter what language
your own code is in.

A failed check shows the expected and actual value, not just "false":

```
  ✗ addition (очікувалось 5, отримано 4)
```

## Functions

| Function | What it checks |
|---|---|
| `newTest(name)` | creates counter state, prints the header |
| `t.assertEqual(actual, expected, label)` | `actual == expected` |
| `t.assertNotEqual(actual, unexpected, label)` | `actual != unexpected` |
| `t.assertTrue(condition, label)` | `condition` is true |
| `t.assertFalse(condition, label)` | `condition` is false |
| `t.assertNull(value, label)` | `value` is `null` |
| `t.assertArrayEqual(actual, expected, label)` | arrays with the same length and elements (not a reference comparison) |
| `t.assertMapEqual(actual, expected, label)` | maps with the same keys and values (not a reference comparison) |
| `t.assertThrows(fn, label)` | calling `fn()` throws an error (`fn` takes no arguments) |
| `t.summary()` | prints the `X/Y passed` summary |

## Exit code for CI

`summary()` only prints the result and doesn't touch the process exit
code — for CI, set it yourself with the built-in `exit(code)`:

```nx
t.summary()
if t.failed > 0 {
    exit(1)
}
```

## Tests

```bash
nx tests/self_test.nx
```

## License

MIT — see [LICENSE](LICENSE). Author: Faneraiy14.
