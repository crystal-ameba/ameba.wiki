# Roadmap

## Rules

  * [ ] Duplicated method
  * [ ] Unneeded private method
  * [ ] Unnecessary if-else/return true/false
  * [ ] Rules for checking specs
  * [ ] Security checks [#79](https://github.com/crystal-ameba/ameba/issues/79)
  * [ ] Raise in `finalize`
  * [ ] ...

## Changes / additions / improvements

  * [x] Autocorrect issues [#34](https://github.com/crystal-ameba/ameba/issues/34)
  * [ ] Semantic analysis
  * [ ] Built-in watcher
  * [ ] Rule property to filter by filetypes/wildcards
  * [x] Ameba extensions
  * [x] Website (better documentation + blog)
  * [ ] ...

## Integrations

  * [x] Emacs — [ameba.el](https://github.com/crystal-ameba/ameba.el)
  * [x] SublimeText — [SublimeLinter-contrib-ameba](https://github.com/epergo/SublimeLinter-contrib-ameba)
  * [ ] Atom
  * [x] VSCode extension — [vscode-crystal-ameba](https://github.com/crystal-ameba/vscode-crystal-ameba)
  * [x] Vim
    * [x] [vim-crystal](https://github.com/rhysd/vim-crystal) via [Syntastic](https://github.com/vim-syntastic/syntastic)
    * [x] via [Ale](https://github.com/w0rp/ale)
  * [x] [Codacy](http://codacy.com) — [codacy-ameba](https://github.com/codacy/codacy-ameba)
  * [ ] [pronto](https://github.com/prontolabs/pronto)

## Extensions

Would be really cool to make ameba more extensible. Let's say if someone would need the linting of `config/*.yml` or `*.ecr` files, he would just create a third-party project, register its own "rules" through Ameba's interface and use it together with the main "engine".

So the runner/formatters/config etc. will remain the same and the developer will need to take care of his own "rules".
