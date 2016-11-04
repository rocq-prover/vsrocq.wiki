You can modify vscode keybindings by pressing `F1` and typing "Preferences: Open Keyboard Shortcuts".

* [CoqIDE](#CoqIDE)
* [Proof General](#ProofGeneral)

## <a name="CoqIDE">CoqIDE</a> (default)
```json
{"command": "extension.coq.reset", "key": "Ctrl+Alt+Home", "when": "editorTextFocus && editorLangId == coq"},
{"command": "extension.coq.interrupt", "key": "Ctrl+Alt+`", "when": "editorTextFocus && editorLangId == coq"},
{"command": "extension.coq.interrupt", "key": "Ctrl+Alt+Break", "when": "editorTextFocus && editorLangId == coq"},
{"command": "extension.coq.stepForward", "key": "Ctrl+Alt+Down", "when": "editorTextFocus && editorLangId == coq"},
{"command": "extension.coq.stepBackward", "key": "Ctrl+Alt+Up", "when": "editorTextFocus && editorLangId == coq"},
{"command": "extension.coq.interpretToPoint", "key": "Ctrl+Alt+Right", "when": "editorTextFocus && editorLangId == coq"},
{"command": "extension.coq.interpretToEnd", "key": "Ctrl+Alt+End", "when": "editorTextFocus && editorLangId == coq"},
{"command": "extension.coq.moveCursorToFocus", "key": "Ctrl+Alt+.", "when": "editorTextFocus && editorLangId == coq"},
{"command": "extension.coq.query.about", "key": "ctrl+shift+a", "when": "editorTextFocus && editorLangId == coq"},
{"command": "extension.coq.query.searchAbout", "key": "ctrl+shift+k", "when": "editorTextFocus && editorLangId == coq"},
{"command": "extension.coq.query.locate", "key": "ctrl+shift+l", "when": "editorTextFocus && editorLangId == coq"},
{"command": "extension.coq.query.check", "key": "ctrl+shift+c", "when": "editorTextFocus && editorLangId == coq"},
{"command": "extension.coq.query.print", "key": "ctrl+shift+p", "when": "editorTextFocus && editorLangId == coq"},
{"command": "extension.coq.display.toggle.implicitArguments", "key": "ctrl+shift+i", "when": "editorTextFocus && editorLangId == coq"},
{"command": "extension.coq.display.toggle.coercions", "key": "ctrl+shift+c", "when": "editorTextFocus && editorLangId == coq"},
{"command": "extension.coq.display.toggle.notations", "key": "ctrl+shift+n", "when": "editorTextFocus && editorLangId == coq"},
{"command": "extension.coq.reset", "key": "Ctrl+Alt+Home", "when": "resourceScheme==coq-view"},
{"command": "extension.coq.interrupt", "key": "Ctrl+Alt+`", "when": "resourceScheme==coq-view"},
{"command": "extension.coq.interrupt", "key": "Ctrl+Alt+Break", "when": "resourceScheme==coq-view"},
{"command": "extension.coq.stepForward", "key": "Ctrl+Alt+Down", "when": "resourceScheme==coq-view"},
{"command": "extension.coq.stepBackward", "key": "Ctrl+Alt+Up", "when": "resourceScheme==coq-view"},
{"command": "extension.coq.interpretToPoint", "key": "Ctrl+Alt+Right", "when": "resourceScheme==coq-view"},
{"command": "extension.coq.interpretToEnd", "key": "Ctrl+Alt+End", "when": "resourceScheme==coq-view"},
{"command": "extension.coq.display.toggle.implicitArguments", "key": "ctrl+shift+i", "when": "resourceScheme==coq-view"},
{"command": "extension.coq.display.toggle.coercions", "key": "ctrl+shift+c", "when": "resourceScheme==coq-view"},
{"command": "extension.coq.display.toggle.notations", "key": "ctrl+shift+n", "when": "resourceScheme==coq-view"}
```

## <a name="ProofGeneral">Proof General</a>
You can manually add your own keybindings for the rest of emacs support, or download an extension that provides some keybindings for you: [vscode-emacs](https://marketplace.visualstudio.com/items?itemName=hiro-sun.vscode-emacs) or [emacs](https://marketplace.visualstudio.com/items?itemName=nisheetjain.emacs). However, not all bindings may be available to assign; more than two chord keys (e.g. `ctrl+c ctrl+a ctrl+b`) are not currently supported by vscode ([#6966](https://github.com/Microsoft/vscode/issues/6966)).

```json
{ "key": "ctrl+c ctrl+n", "command": "extension.coq.stepForward", "when": "editorTextFocus && editorLangId == 'coq'"},
{ "key": "ctrl+c ctrl+u", "command": "extension.coq.stepBackward", "when": "editorTextFocus && editorLangId == 'coq'" },
{ "key": "ctrl+c ctrl+enter", "command": "extension.coq.interpretToPoint", "when": "editorTextFocus && editorLangId == 'coq'" },
{ "key": "ctrl+c ctrl+b", "command": "extension.coq.interpretToEnd", "when": "editorTextFocus && editorLangId == 'coq'" },
{ "key": "ctrl+c ctrl+r", "command": "extension.coq.reset", "when": "editorTextFocus && editorLangId == 'coq'" },
{ "key": "ctrl+c ctrl+c", "command": "extension.coq.interrupt", "when": "editorTextFocus && editorLangId == 'coq'" },
{ "key": "ctrl+c ctrl+n", "command": "extension.coq.stepForward", "when": "resourceScheme==coq-view"},
{ "key": "ctrl+c ctrl+u", "command": "extension.coq.stepBackward", "when": "resourceScheme==coq-view" },
{ "key": "ctrl+c ctrl+enter", "command": "extension.coq.interpretToPoint", "when": "resourceScheme==coq-view" },
{ "key": "ctrl+c ctrl+b", "command": "extension.coq.interpretToEnd", "when": "resourceScheme==coq-view" },
{ "key": "ctrl+c ctrl+c", "command": "extension.coq.interrupt", "when": "resourceScheme==coq-view" },
```