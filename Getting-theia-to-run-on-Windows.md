1. goto `solidity-ide/extensions/vscode-theia`
1. copy the [generated vscode extension](https://github.com/Yakindu/solidity-ide/wiki/Create-VSCode-Extension) to the _plugins_-folder
1. open commandline
1. run `yarn`
1. run `yarn theia build`
1. run `yarn theia start ./my-workspace --hostname 0.0.0.0 --port 8080 --plugins=local-dir:./plugins`
1. open `http://localhost:8080` in your browser