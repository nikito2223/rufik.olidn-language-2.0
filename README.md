# Olidn Language Support for VS Code

Lightweight editor support for Olidn source files. The extension contributes TextMate syntax highlighting, comment and
bracket handling, indentation rules, and starter snippets. It does not install a compiler or language server.

## Features

- Syntax highlighting for `.old` and `.olm` files
- Cyrillic identifiers, strings, chars, numbers, comments, declarations, and operators
- Olidn-specific syntax such as `Type[]`, `List<T>`, `for-in`, `=>`, `@NaN`, and `float++`
- Automatic indentation, bracket pairing, and line/block comments
- Snippets for `OldApplication`, classes, functions, arrays, lists, and loops

## Try it in VS Code

1. Open this folder in VS Code.
2. Press `F5` to launch an Extension Development Host.
3. Open an `.old` file or create one with the `mainold` snippet.

To install it locally without packaging, copy this folder to:

```text
%USERPROFILE%\.vscode\extensions\rufik.olidn-language-support-0.2.0
```

Restart VS Code and open an `.old` or `.olm` file.

## Example

```olidn
import System.Display;

class Main {
    public int: Main() {
        int[]: values = [10, 20, 30];
        for (int: value in values) {
            print(value);
        }
        return 0;
    }
}
```

## Scope

This package provides editor conveniences only. Compilation, diagnostics, formatting, and code completion are not
implemented by the extension.
