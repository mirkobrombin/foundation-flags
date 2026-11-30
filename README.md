# flags

Command line flags for Foundation programs, read and reported exactly as Go's `flag` package does:
the same syntax, the same error messages and the same usage text, so a program ported from Go keeps
its command line.

- `NewSet` starts the flags of a program; `String`, `Bool` and `Int` define one each, with a default
  and a usage line.
- `Parse` reads `-name value`, `-name=value` and `--name`. A bool flag takes a value only after `=`.
  Parsing stops at the first argument that is not a flag and after `--`; `Args` gives the rest.
- `Outcome.Help` tells that `-h` or `-help` asked for the usage. `Outcome.Failure` holds why the
  arguments were refused, such as `flag provided but not defined: -x`.
- `Usage` writes `Usage of <program>:` and the flags in the order of their names, as `PrintDefaults`
  does. A word in back quotes in a usage line names the value the flag takes.
- Numbers are read as `strconv.ParseInt` reads them with base 0: decimal, `0x`, `0o`, `0b` or a
  leading `0`, with underscores between digits after a prefix.

## Use

```
dependency flags ^0.1.0 registry foundation
```

```foundation
import flags
import std.io
import std.text
import texts

fn main(arguments [String]) i32 {
    var set = flags.NewSet("serve")
    set.String("root", "/", "root of the `directory` to serve")
    set.Bool("verbose", false, "say what happens")
    var given = texts.NewList()
    for value in arguments {
        given.Append(text.Copy(value))
    }
    const outcome = set.Parse(given)
    if outcome.Help {
        // Nothing can be done about a standard error that is closed.
        discard io.WriteStderrText(set.Usage())
        return 0
    }
    if outcome.Failure != "" {
        // Nothing can be done about a standard error that is closed.
        discard io.WriteStderrText(outcome.Failure + "\n" + set.Usage())
        return 2
    }
    0
}
```

## License

MIT OR Apache-2.0.
