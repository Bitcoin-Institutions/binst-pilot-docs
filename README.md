# BINST documentation

Source of the BINST book: a technical description of the BINST metaprotocol and its pilot implementation.
The published edition is at <https://bitcoin-institutions.github.io/binst-pilot-docs/>.

## Layout

- `src/SUMMARY.md`: table of contents
- `src/protocol/status.md`: the status of every component. This page is the reference that the other pages, and the READMEs of the other BINST repositories, follow
- `src/protocol/glossary.md`: defined terms
- `src/protocol/threat-model.md`: assumptions, adversaries and what enforces each property

## Build

The site is built with [mdBook](https://rust-lang.github.io/mdBook/) 0.4.40.

```bash
cargo install mdbook --version 0.4.40 --locked
mdbook build        # output in book/
mdbook serve        # local preview
```

A push to `main` publishes the book through GitHub Pages (`.github/workflows/deploy.yml`).

## Editorial rules

1. A capability is described with one of the status words defined in `status.md`.
2. A guarantee is stated together with what enforces it and what it assumes.
3. A statement about an external system carries a source and the date on which it was checked.
4. Page addresses are stable. A page that is renamed keeps its file name.
