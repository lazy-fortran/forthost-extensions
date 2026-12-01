# forthost-extensions delivery plan

Each extension lands with a test project that shows highlighting in fortedit
and in FortShell, and one diagnostic and go-to-definition against the real
language server where the server offers both.

## E1: languages used daily

Depends on forthost H2 (extension host) and fortedit M2 (language server
client). `markdown` comes first, as part of forthost H2.

| Extension | Grammar | Language server | Formatter |
|---|---|---|---|
| `markdown` | tree-sitter-markdown | marksman | none |
| `fortran` | tree-sitter-fortran | fortls | [fluff](https://github.com/lazy-fortran/fluff) (lazy-fortran's linter and formatter) |
| `python` | tree-sitter-python | basedpyright | ruff |
| `c-cpp` | tree-sitter-c, tree-sitter-cpp | clangd | clang-format |
| `julia` | tree-sitter-julia | LanguageServer.jl | JuliaFormatter |
| `tex` | tree-sitter-latex | texlab | latexindent |
| `typst` | tree-sitter-typst | tinymist | typstyle |
| `rust` | tree-sitter-rust | rust-analyzer | rustfmt |
| `go` | tree-sitter-go | gopls | gofmt |
| `data` | tree-sitter-toml, tree-sitter-json, tree-sitter-yaml | taplo, vscode-json-language-server, yaml-language-server | taplo, none, yamlfmt |
| `build` | tree-sitter-bash, tree-sitter-cmake, tree-sitter-make | bash-language-server, neocmakelsp, none | shfmt, gersemi, none |

fortedit's first version highlights Markdown with a Markdown lexer written in
Fortran inside fortedit. It moves here as the `markdown` extension once the
extension host exists.

## E2: tools

- [ ] `preview`: Markdown, Typst and LaTeX pages from a typesetting engine in
      a child process, scrolled in step with the source.
- [ ] `modal`: modal editing in the style of Vim and Helix (built in).
- [ ] `agents`: agent panel over ACP. Depends on forthost H3.
- [ ] `themes`: light and dark themes beyond the defaults.
