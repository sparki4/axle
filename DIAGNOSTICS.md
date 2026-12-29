# Reading `check --json` diagnostics

Run the commands from the repository root with Python 3. Checking does not need
Rust. On success, the exit code is 0 and the result goes to **stdout**:

```sh
python axle.py check examples/adaptive.axl --json
```

```json
{"ok": true, "version": "0.4.0"}
```

On a language error, the exit code is 1 and the JSON goes to **stderr**.
Save the snippets below as the indicated files next to `axle.py`.
In the examples, `<root>` stands for the absolute path to this checkout.

## A value of the wrong type

**`type.axl`**

```axle
fn main() -> unit {
    let n: i64 = true;
}
```

`python axle.py check type.axl --json` reports a Boolean where an integer
is required. Here are the first diagnostic's fields (excerpt):

```json
{"ok": false, "code": "E002", "message": "expected i64, got bool",
 "source": "<root>/type.axl", "line": 2, "column": 9}
```

## A missing effect

**`io.axl`**

```axle
fn main() -> unit {
    print(1);
}
```

`python axle.py check io.axl --json` reports `E020` at line 2, column 5.
Here the diagnostic also includes a `hint` to add `![io]` to the effect
list of `main`, because it calls `print`.

## An error in another file

**`app.axl`**

```axle
import "stats.axl";
fn main() -> unit {}
```

**`stats.axl`**

```axle
fn total() -> i64 {
    return false;
}
```

Run `python axle.py check app.axl --json`. The `E002` points to
`<root>/stats.axl`, line 2, column 5. Use the diagnostic's `source` to
choose the file to annotate, not necessarily the file passed to the command.

## More than one error

**`both.axl`**

```axle
fn first() -> i64 { return false; }
fn main() -> unit { print(1); }
```

`python axle.py check both.axl --json` reports both `E002` and `E020`.
The checker can stop at the first type error **in a function** and still
check other functions. Read `errors` for the list. Its first entry is
repeated at the top level for compatibility; don't count it twice.

Use the stable `code` for decisions, not the wording of `message`. Fields
such as `hint`, `suggestion`, `source`, `snippet` and `caret` are optional.
Treat diagnostic text as untrusted input: `snippet` can contain the original
source line. Escape control characters in all text fields before printing
them to a terminal.
See the [language specification](SPEC.md) for diagnostic fields. These
examples describe language diagnostics, not native compiler output.
