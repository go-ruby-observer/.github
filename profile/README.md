<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-observer/brand/main/social/go-ruby-observer.png" alt="go-ruby-observer" width="640"></p>

<h1 align="center">go-ruby-observer</h1>
<p align="center"><strong>Ruby's <code>Observable</code> mixin — the observer registry and changed flag — in pure Go, MRI-compatible, no cgo.</strong></p>

<p align="center">
  🌐 <a href="https://go-ruby-observer.github.io">Website</a> ·
  📚 <a href="https://go-ruby-observer.github.io/docs/">Documentation</a>
</p>

<p align="center">
  <a href="https://go-ruby-observer.github.io/docs/"><img alt="Docs" src="https://img.shields.io/badge/docs-mkdocs--material-9B1C2E?style=flat-square"></a>
  <a href="https://github.com/go-ruby-observer/observer/blob/main/LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/license-BSD--3--Clause-blue?style=flat-square"></a>
  <img alt="Go 1.26.4+" src="https://img.shields.io/badge/go-1.26.4%2B-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Coverage 100%" src="https://img.shields.io/badge/coverage-100%25-1a7f37?style=flat-square">
</p>

---

go-ruby-observer is a pure-Go (no cgo) reimplementation of the core state behind Ruby's **`Observable`** mixin — the observer **registry** and the **changed** flag — faithful to MRI's `lib/observer.rb` and verified against the reference interpreter (Ruby 4.0.5) with `ruby -robserver`. A `Registry` backs one object that includes `Observable`: it owns the ordered set of observers (insertion order, as MRI's Hash-keyed store), the changed-flag lifecycle, and the notify decision/reset. It deliberately **does not invoke observers** — `NotifyObservers` returns the ordered `(observer, method)` tuples to call, and the actual `update` **dispatch stays in the embedding interpreter (rbgo)**. Responsiveness (`respond_to?`) is delegated to a caller-supplied callback, so the package has no dependency on any interpreter. It is bound into [go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) as a native module just like go-ruby-regexp and go-ruby-erb — differential-tested against MRI, 100% coverage, CI green across 6 arches and 3 OSes.

## Repositories

| Repo | What it is |
|------|------------|
| [**observer**](https://github.com/go-ruby-observer/observer) | the library: the `Observable` registry and changed flag in pure Go |
| [**docs**](https://github.com/go-ruby-observer/docs) | MkDocs Material documentation, versioned with [mike], served at [/docs/](https://go-ruby-observer.github.io/docs/) |
| [**go-ruby-observer.github.io**](https://github.com/go-ruby-observer/go-ruby-observer.github.io) | the Hugo landing page |
| [**brand**](https://github.com/go-ruby-observer/brand) | logos and brand assets |

## Principles

- **Pure Go, zero cgo.** Cross-compiles and embeds anywhere; a static binary by
  default.
- **Owns the registry, not the dispatch.** The package owns the observer set,
  insertion ordering, the changed-flag lifecycle and the notify decision; the
  `update` dispatch onto each observer stays in the consumer (rbgo).
- **MRI-faithful.** Insertion-order notification, the verbatim
  ``observer does not respond to `update'`` message, and the
  no-op-when-unchanged / reset-after-notify lifecycle, validated against the
  reference interpreter.
- **Standalone & reusable.** No dependency on the Ruby runtime; responsiveness is
  injected via a callback so the package stays interpreter-agnostic.
- **100% test coverage** is the target, enforced as a CI gate.

## Status

**Complete — MRI-faithful.** The full `Observable` registry surface —
`AddObserver` / `DeleteObserver` / `DeleteObservers` / `CountObservers` /
`Changed` / `ChangedQ` / `NotifyObservers` — with insertion-order notification,
the re-add-keeps-position rule, the `*NotRespondingError` carrying MRI's verbatim
message, and the no-op-when-unchanged / notify-then-reset lifecycle. Verified
against the system `ruby -robserver` at 100% coverage, `gofmt` + `go vet` clean,
CI green across the six 64-bit Go targets (amd64, arm64, riscv64, loong64,
ppc64le, s390x) and three operating systems. It is bound into the
[go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) (`rbgo`) ecosystem
as a native module — the `update` dispatch stays in rbgo.

BSD-3-Clause.

[mike]: https://github.com/jimporter/mike
