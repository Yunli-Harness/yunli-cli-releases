# yunli CLI releases

Release binaries of the `yunli` command-line tool. This repository holds release assets only; the source is private.

Install (Linux, amd64 / arm64):

```sh
curl -fsSL https://yunli.ai/install.sh | sh
```

Every release carries `SHA256SUMS` and its minisign signature `SHA256SUMS.minisig`; `install.sh` verifies both before installing.
macOS and Windows builds are coming.
