## Tips
* Use the [prettify-symbols-mode](https://marketplace.visualstudio.com/items?itemName=siegebell.prettify-symbols-mode) extension to support fancy notation.
* Ubuntu + vnc/rdp & can't run vscode? See: https://github.com/Microsoft/vscode/issues/3451
* You can manually specify how to load a proof-view externally. For example:
    * *Mac OS X*: "coq.externalViewUrlCommand": "'/Applications/Google Chrome.app/Contents/MacOS/Google Chrome' ${url}"
    * "coq.externalViewUrlCommand": "firefox ${url}"
