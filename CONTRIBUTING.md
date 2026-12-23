# Contributing to Dark+ Modern

## Use the existing palette

Use only colors already defined in [Dark+ Modern.xml](Dark%2B%20Modern.xml). This applies to the main theme, User Defined Languages (UDLs), and plugin styles, including foregrounds and backgrounds. Match the existing default foreground and editor background when defining styles for plain text.

See the [palette reference](docs/palette.md) for the full list of colors and examples of where the theme uses them.

## Preserve the meaning of each color

Choose colors by the meaning of the token. For a new language or lexer, look for the equivalent token in an existing language and follow that mapping.

| Token role | Color | Where to use it |
| --- | --- | --- |
| Comments | `#6A9955` | Line comments, block comments, and documentation comments |
| Strings | `#CE9178` | Quoted string literals |
| Variables | `#9CDCFE` | Variable names and references |
| Numbers | `#B5CEA8` | Numeric literals |

Reserve comment colors exclusively for comments. Use the appropriate semantic color for operators, delimiters, directives, and other syntax.

When a lexer groups unrelated tokens under one style, use the default foreground if a single semantic color would misrepresent them. For example, a keyword rule that also matches part of a URL should leave that text at the default foreground.

## Match the existing font styles

Follow the theme's use of bold and italic for the equivalent token role. For example, if the closest existing lexer uses italic for comments, use italic for the same kind of comment in the new lexer.

## Test highlighting in context

For each new highlighting rule, check one example that should match and one similar example that should keep its usual style. For an AdGuard filter, verify that `! comment` is styled as a comment and that the `!` in `||example.org/path!name^` leaves the rest of the rule in its usual style.

## Document how to enable new UDLs

Add each new UDL to [the plugin and UDL documentation](plugins/README.md) and explain how users can select it. For UDLs included in the standard installation, also update [install.cmd](install.cmd) and the installation section of [README.md](README.md).

List only extensions specific to the language or format. If users save files with a generic extension such as `.txt`, tell them to select the UDL from the **Language** menu so ordinary text files keep their default highlighting.
