# Documentation

`docs/` holds this repo's stable documentation: the decisions (ADRs) in [adr/](adr/) and the inherited rules in [agents/](agents/project.md). Usage lives in the [README](../README.md); the API reference is the package documentation on pkg.go.dev, generated from each package's `doc.go` and the doc comments.

A change is not done until the documentation it affects is updated (I6). The index below maps code paths to their documents: before opening a PR, run `mise run docs-update -- helpers` from the workbench, update what it lists in the same PR, and add a row (and its document) the first time a change touches an area no row covers.

## Documentation index

One row per documented area. Code paths are globs from the repo root, each in backticks and separated by commas (`**` any depth, `*` within one folder); documents and the contract are links relative to this folder.

| Area | Code paths | Documents | Contract |
|---|---|---|---|
| `info` | `info/**` | [README.md](../README.md) | |
| `async` | `async/**` | [README.md](../README.md), [adr/0001-async-get-deep-copy.md](adr/0001-async-get-deep-copy.md) | |
| `txml` | `txml/**` | [README.md](../README.md) | |
