```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: RMG_Input",
            "type": "python",
            "request": "launch",
            "program": "${userHome}/Code/RMG-Py/rmg.py",
            "console": "integratedTerminal",
            "python": "${userHome}/mambaforge/envs/rmg_env/bin/python",
            "justMyCode": false,
            "args": ["${input:pickDir}/input.yml"]
        },
        {
            "name": "Python: ARC_Input",
            "type": "python",
            "request": "launch",
            "program": "${userHome}/Code/ARC/ARC.py",
            "console": "integratedTerminal",
            "python": "${userHome}/mambaforge/envs/arc_env/bin/python",
            "justMyCode": false,
            "args": ["${input:pickDir}/input.yml"]
        },
        {
            "name": "Python: ARC_Test",
            "type": "python",
            "request": "launch",
            "program": "${input:pickTestARC}",
            "console": "integratedTerminal",
            "python": "${userHome}}/mambaforge/envs/arc_env/bin/python",
            "justMyCode": false,
        },
        {
            "name": "Python: T3_Input",
            "type": "python",
            "request": "launch",
            "program": "~/Code/RMG-Py/rmg.py",
            "console": "integratedTerminal",
            "python": "${userHome}/mambaforge/envs/t3_env/bin/python",
            "justMyCode": true,
            "args": ["-p","${input:pickDir}/input.py"]
        },
        {
            "name": "Python: T3_Test",
            "type": "python",
            "request": "launch",
            "program": "${input:pickTestT3}",
            "console": "integratedTerminal",
            "python": "${userHome}/mambaforge/envs/t3_env/bin/python",
            "justMyCode": true,
        }
    ],
    "inputs": [
        {
            "id": "pickDir",
            "type": "command",
            "command": "extension.commandvariable.file.pickFile",
            "args":{
                "include":"**/*",
                "display": "fileName",
                "description": "Subdirectory to process",
                "showDirs": true,
                "fromFolder":{"fixed":"${userHome}/"}
            }
        },
        {
            "id": "pickTestARC",
            "type": "command",
            "command": "extension.commandvariable.file.pickFile",
            "args":{
                "include":"**/*_test.py",
                "display": "fileName",
                "description": "Choose a test to run",
                "showFiles": true,
                "fromFolder":{"fixed":"${userHome}/Code/ARC/arc"}
            }
        },
        {
            "id": "pickTestT3",
            "type": "command",
            "command": "extension.commandvariable.file.pickFile",
            "args":{
                "include":"**/test_*.py",
                "display": "fileName",
                "description": "Choose a test to run",
                "showFiles": true,
                "fromFolder":{"fixed":"${userHome}/Code/T3/"}
            }
        }
    ]
}
```