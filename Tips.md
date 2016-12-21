## Tips
* Use the [prettify-symbols-mode](https://marketplace.visualstudio.com/items?itemName=siegebell.prettify-symbols-mode) extension to support fancy notation.
* Or see [[Latex Snippets]] for a convenient way to insert Unicode characters.
* To hide *.{vo, v.d, glob, aux} files from vscode's sidebar, open your user or workspace settings and add:
```json
"files.exclude": {
    "**/*.{vo,v.d,glob,aux,bak}": true
}
```
* Ubuntu + vnc/rdp & can't run vscode? See: https://github.com/Microsoft/vscode/issues/3451
* You can manually specify how to load a proof-view externally. For example:
    * *Mac OS X*: "coq.externalViewUrlCommand": "'/Applications/Google Chrome.app/Contents/MacOS/Google Chrome' ${url}"
    * "coq.externalViewUrlCommand": "firefox ${url}"
