1. install missing dependencies/programs and add them to the PATH variable in windows:
* NodeJS 8
* yarn per npm with the global flag(-g)
* python(2?/3?)
* .NET 2.(0?) SDK
2. execute as admin: `npm install -g --production windows-build-tools`
3. run `yarn install`
4. goto `theia\app`
5. run `yarn start`
6. open `http://localhost:8080` in your browser