* Ensure that NPM is installed
* Navigate into `solidity-ide/extensions/vscode`
* Open Commandline
* Enter `gradlew clean build vscodeExtension`
* The generated extension _vscode-extension-self-contained-x.x.x-SNAPSHOT.vsix_ can be found in `solidity-ide/extensions/vscode/vscode-extension-self-contained/build/vscode`


To update the version number of the extension you have to change the version parameter in in `solidity-ide/extensions/vscode/vscode-extension-self-contained/package.json`.
