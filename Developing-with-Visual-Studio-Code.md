# Developing with Visual Studio Code 

NOTE: These steps are up-to-date for Mac OSX users, Windows users might need some other plugins.

With the transition to native CMake builds, usage with Visual Studio Code works nearly natively. 
There are some plugins needed however:

## Extensions
 
### C/C++ Extension Pack
Extension ID: `ms-vscode.cpptools-extension-pack`

<img width="1040" alt="image" src="https://user-images.githubusercontent.com/7323455/182060673-80420675-b5bb-4a6e-b11f-49f439de560e.png">

### Code LLDB
Extension ID: `vadimcn.vscode-lldb`

You will need this extension in to allow debugging on Mac OSX. Use this with the `launch.json` configuration below.

<img width="1055" alt="image" src="https://user-images.githubusercontent.com/7323455/182060836-24aabf29-a3f4-4a0b-b4ca-9ffcc6b01d21.png">

The following is in my `launch.json`

launch.json
```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.c  om/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "type": "lldb",
            "request": "custom",
            "name": "debug-darwin-x86_64/tremulous",
            "targetCreateCommands": [
                "target create ${workspaceFolder}/build/debug-darwin-x86_64/tremulous"
            ],
            "processCreateCommands": [
                "settings set target.run-args value1 value2 value3",
                "process launch"
            ]
        },
        {
            "type": "lldb",
            "request": "custom",
            "name": "release-darwin-x86_64/tremulous",
            "targetCreateCommands": [
                "target create ${workspaceFolder}/build/release-darwin-x86_64/tremulous"
            ],
            "processCreateCommands": [
                "settings set target.run-args value1 value2 value3",
                "process launch"
            ]
        },
        {
            "type": "lldb",
            "request": "custom",
            "name": "Connect to GrangerHub [1.1]",
            "targetCreateCommands": [
                "target create ${workspaceFolder}/build/debug-darwin-x86_64/tremulous"
            ],
            "processCreateCommands": [
                "settings set target.run-args connect 162.248.95.116:27341 \-1",
                "process launch"
            ]
        }
    ]
}
```
