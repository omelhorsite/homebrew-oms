# homebrew-oms

Homebrew tap for the omelhorsite command line tools. The formulas are generated
by `tools/publish.sh` in
[afonsopc/oms-packages](https://github.com/afonsopc/oms-packages) and download
tarballs from <https://afonsopc.github.io/oms-packages>.

```sh
brew tap afonsopc/oms https://github.com/afonsopc/homebrew-oms
brew trust afonsopc/oms
brew install oms
brew install omsf   # Linux only for now
```

Homebrew will not load a formula from a third-party tap until the tap is
trusted, so `brew trust` is required rather than advisory.

| Formula | Version | Platforms |
| --- | --- | --- |
| `oms` | 0.4.1 | macOS and Linux, needs node 20 or newer |
| `omsf` | 0.1.0 | Linux amd64 and arm64, needs fuse3 |

Debian and Ubuntu users can use the signed apt repository instead, which is
described on <https://afonsopc.github.io/oms-packages>.

Editing a formula here by hand is pointless: the next publish overwrites it.
