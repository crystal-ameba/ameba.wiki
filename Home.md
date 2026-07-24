# Roadmap

## Rules

  * [x] Duplicated method [#697](https://github.com/crystal-ameba/ameba/issues/697)
  * [ ] Unneeded private method
  * [ ] Rules for checking specs
  * [ ] Security checks [#79](https://github.com/crystal-ameba/ameba/issues/79)
  * [ ] Raise in `finalize`
  * [ ] ...

## Changes / additions / improvements

  * [x] Autocorrect issues [#34](https://github.com/crystal-ameba/ameba/issues/34)
  * [ ] Semantic analysis
  * [ ] Built-in watcher
  * [x] Ameba extensions
  * [ ] ...

# Integrations

  * [x] Language Server — [ameba-ls](https://github.com/crystal-ameba/ameba-ls)
  * [x] Zed — [zed-crystal](https://github.com/crystal-lang-tools/zed-crystal)
  * [x] VS Code — [vscode-crystal-ameba](https://github.com/crystal-ameba/vscode-crystal-ameba)
  * [x] Sublime Text — [SublimeLinter-contrib-ameba](https://github.com/epergo/SublimeLinter-contrib-ameba)
  * [x] Vim
    * [x] [vim-crystal](https://github.com/rhysd/vim-crystal)
      * [x] via [Syntastic](https://github.com/vim-syntastic/syntastic)
      * [x] via [Ale](https://github.com/w0rp/ale)
  * [x] Emacs — [ameba.el](https://github.com/crystal-ameba/ameba.el)
  * [x] [Codacy](https://www.codacy.com) — [codacy-ameba](https://github.com/codacy/codacy-ameba)
  * [ ] [pronto](https://github.com/prontolabs/pronto)

# Fine-tuning

## Parallelism

`CRYSTAL_WORKERS` environment variable allows configuring at runtime the number of parallel workers for Ameba (defaults to the number of logical CPU cores). To disable the parallelism altogether, set the value to `1`.
