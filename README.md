# Burin Code releases

This repository is reserved for signed Burin Code downloads. **No release has been
published yet**, so there is nothing to download here and `brew install burin`
does not work. Source code and issues live in
[burin-labs/burin](https://github.com/burin-labs/burin).

Burin is a free, open-source hobby project. You bring your own model key.

## Install

Build it from source. The
[Burin README](https://github.com/burin-labs/burin#install-from-source) has the steps
for the terminal UI (macOS, Linux, Windows) and the macOS IDE.

## What a release would contain

If a release is published, it carries:

- `Burin.Code.dmg`: the macOS app, signed with a Developer ID and notarized by Apple.
- `burin-<target>.tar.gz`: the terminal UI for macOS (Apple silicon and Intel) and
  Linux (x86_64 and arm64), plus `burin-x86_64-pc-windows-msvc.zip` for Windows.
- `release.json`: the manifest. It lists every asset with its SHA-256 and size.

## Verify a download

Compare the file's SHA-256 with the value `release.json` lists for it:

```sh
shasum -a 256 Burin.Code.dmg
```

## License

Burin Code is open source under the MIT License or the Apache License 2.0, at your option. See [LICENSE](LICENSE).
