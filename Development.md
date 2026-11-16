# Development

```bash
python3 Scripts/dotnet.py verify        # build, tests, and the warnings on the lines you changed
python3 Scripts/dotnet.py test          # tests only
python3 Scripts/dotnet.py packages --vulnerable
python3 Scripts/find.py SomeSymbol      # where a symbol is used, without obj/, bin/ and generated code
python3 Scripts/spdx.py check           # every source file carries the licence lines
python3 Scripts/dotnet.py publish --dry-run   # verify, pack every package into nupkg/ and list what each holds
python3 Scripts/dotnet.py publish       # the same, then push them as the next version (--private: the private feed)
python3 Scripts/repo.py --help          # branch, commit, push, issues, pull requests
```

CI runs the same `verify` and `spdx.py check`, so a green pipeline and a green local run mean the same
thing.

## Versioning

One version for every package, the `<Version>` in `Directory.Build.props`. `dotnet.py publish` keeps it in step with the
feed and pushes all packages under it.

## Performance

- `Span<T>` / `ReadOnlySpan<T>` where it removes allocations
- Incremental source generators
- `GeneratedRegex` instead of runtime-compiled patterns
- Frozen collections for the lookup tables

## Dependencies

- `Istarnova`: **NetEscapades.EnumGenerators** 1.0.0-beta21, the enum generator `[EnumExtras]` builds on
- `Istarnova.Export`: **ClosedXML** 0.105.1 (Excel) and **CsvHelper** 33.1.0 (CSV)
- the building blocks: see the table under *Packages*
