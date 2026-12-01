# forthost-extensions

Extensions for the hosts built on
[forthost](https://github.com/lazy-fortran/forthost):
[fortedit](https://github.com/lazy-fortran/fortedit) and
[FortShell](https://github.com/lazy-fortran/fortshell). One directory holds one
extension. A language extension gives highlighting, folding, indentation and a
language server, and it works wherever its document kind appears: in fortedit,
in FortShell's code cells and in the source pane next to a typeset page.

Status: design. [PLAN.md](PLAN.md) lists the extensions in delivery order.
There is no code yet.

## Extension types

| Type | Contents |
|---|---|
| Declarative | `extension.toml` with grammar, highlight queries, themes, snippets, key maps, language server and formatter commands |
| Process | A program speaking forthost's JSON-RPC protocol over standard input and output |
| Built in | A Fortran module that a host compiles in |

forthost milestone H2 ([PLAN.md](https://github.com/lazy-fortran/forthost/blob/main/PLAN.md))
defines the manifest and the protocol.

forthost-extensions is MIT licensed ([LICENSE](LICENSE)). Grammars from other
projects keep their own licences, listed in each extension's directory.
