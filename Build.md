### Prerequisites
* VS Code 1.7.0 or higher
* NodeJS 6 or higher
    * you might want to update `npm` via `npm install npm@latest -g`
* Typescript (`npm install typescript -g`)

### Build
1. *first time:* `make deps`
2. `make compile`: compile everything
3. `make vsix`: compile everything and create an extension file that can be loaded by vscode
