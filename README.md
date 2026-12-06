# Elixir Language for Orca

An [Orca](https://github.com/stablyai/orca) plugin for Elixir and Phoenix developers.
It is a `data` plugin: no code runs and it asks for no capabilities, so it installs in one click.
It needs Orca 1.4.246 or later.

## Install

In Orca, find **Elixir Language** by `hongsw` in Settings → Plugins, or from a terminal:

```sh
orca plugin install hongsw/orca-elixir
```

## What it does


Highlights Elixir source (`.ex`, `.exs`, `mix.lock`), Embedded Elixir templates (`.eex`, `.leex`)
and Phoenix HTML templates (`.heex`, `.html.eex`, `.html.leex`): modules, functions, atoms,
sigils (including `~H` HEEx sigils inside `.ex` files), module attributes, documentation
heredocs and `<%= %>` / `{...}` interpolation.

Orca colours `.ex` and `.exs` with a basic built-in Elixir grammar and shows `.heex` and `.eex`
files without colours. From Orca 1.4.246, an enabled plugin syntax takes precedence, so while
this plugin is on these files use the full TextMate grammar.

It also adds four entries to the tab bar **+** menu and the command palette:

| Entry | Creates |
| --- | --- |
| New Elixir module | A module with `@moduledoc`, a doctest-friendly `@doc` and a `@spec` |
| New Elixir GenServer | A supervised counter GenServer with client API and `@impl` callbacks |
| New ExUnit test | An `async: true` ExUnit case with `doctest` and a `describe` block |
| New HEEx template | A Phoenix template with `:if`, `:for`, `{...}` interpolation and `<.link>` |

The TextMate grammars are from
[elixir-lsp/vscode-elixir-ls](https://github.com/elixir-lsp/vscode-elixir-ls) at commit
`72c89d1cc38e9e4a4c54d6715e4372338df976e7` (`syntaxes/elixir.json`, `eex.json` and
`html-eex.json`), unchanged. Their MIT license is included as `syntaxes/elixir-ls-LICENSE.txt`.
The HTML grammar they embed (`text.html.basic`) is not part of this plugin, so plain HTML tags in
`.heex` files stay uncoloured while the Elixir inside them is highlighted.

## Screenshots

Taken in Orca with the default dark theme.

| `.ex` (GenServer) | `.exs` (ExUnit test) |
| --- | --- |
| ![counter.ex highlighted in Orca](docs/screenshots/counter-ex.png) | ![example_test.exs highlighted in Orca](docs/screenshots/example_test-exs.png) |
| `.ex` (`~H` sigil) | `.heex` (Phoenix template) |
| ![greeting.ex highlighted in Orca](docs/screenshots/greeting-ex.png) | ![greeting.html.heex highlighted in Orca](docs/screenshots/greeting-html-heex.png) |

## Licence

MIT, see [LICENSE](LICENSE). The bundled grammars are MIT-licensed by the vscode-elixir-ls
authors; their notice is in [syntaxes/elixir-ls-LICENSE.txt](syntaxes/elixir-ls-LICENSE.txt).

This is a community plugin. It is not made or endorsed by Stably, the Orca team, or the Elixir
or Phoenix projects.
