# Roadmap

## Rules

  * [x] Useless assignments
  * [x] Unused arguments
  * [x] Shadowed argument
  * [x] Shadowing outer variable
  * [ ] Duplicated method
  * [ ] Unneeded private method
  * [x] Unreachable code
  * [x] Redundant `.with_index`, `.with_object`, `each_with_index`, `each_with_object`
  * [x] Expression in a void context
  * [x] Unnecessary next/return
  * [ ] Unnecessary if-else/return true/false
  * [ ] Rules for checking specs
  * [ ] Security checks [#79](https://github.com/veelenga/ameba/issues/79)
  * [ ] Raise in `finalize`
  * [ ] Excessive allocations, see [comments](https://twitter.com/bararchy/status/1318788541418213376) [#385](https://github.com/veelenga/ameba/issues/385)
  * [ ] ...

## Changes / additions / improvements

  * [x] Show end location of the error (`node.end_location`)
  * [x] Add an option to display affected code in `DotFormatter`
  * [x] Add severity `error`/`warning`/`refactoring` etc.
  * [x] Rename `Error` and `source.errors` to the entity that fits better (i.e. `Issue`, `source.issues`)
  * [x] Use namespaces for rules, i.e. `Lint`, `Style` etc.
  * [x] Autocorrect issues [#34](https://github.com/veelenga/ameba/issues/34)
  * [ ] Semantic analysis
  * [ ] Built-in watcher
  * [ ] Rule property to filter by filetypes/wildcards
  * [x] Ameba extensions
  * [x] Website (better documentation + blog)
  * [ ] ...

## Integrations

  * [x] Emacs — [ameba.el](https://github.com/veelenga/ameba.el)
  * [x] SublimeText — [SublimeLinter-contrib-ameba](https://github.com/epergo/SublimeLinter-contrib-ameba)
  * [ ] Atom — [atom-linter-ameba](https://github.com/crystal-lang-tools/atom-linter-ameba)
  * [x] VSCode extension — [vscode-crystal-ameba](https://github.com/veelenga/vscode-crystal-ameba)
  * [x] Vim
    * [x] [vim-crystal](https://github.com/rhysd/vim-crystal) via [Syntastic](https://github.com/vim-syntastic/syntastic)
    * [x] via [Ale](https://github.com/w0rp/ale)
  * [ ] [Scry](https://github.com/crystal-lang-tools/scry) / [lsp](https://github.com/crystal-lang-tools/lsp) — [#37](https://github.com/veelenga/ameba/issues/37)
  * [ ] [Code Climate](https://codeclimate.com)
  * [x] [Codacy](http://codacy.com) — [codacy-ameba](https://github.com/codacy/codacy-ameba)
  * [ ] [pronto](https://github.com/prontolabs/pronto)

## Extensions

Would be really cool to make ameba more extensible. Let's say if someone would need the linting of `config/*.yml` or `*.ecr` files, he would just create a third-party project, register its own "rules" through Ameba's interface and use it together with the main "engine".

So the runner/formatters/config etc. will remain the same and the developer will need to take care of his own "rules".
