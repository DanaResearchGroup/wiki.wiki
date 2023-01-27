# Debug Configurations

```json
{    
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: RMG_Env",
            "type": "python",
            "request": "launch",
            "program": "~/Code/RMG-Py/rmg.py",
            "console": "integratedTerminal",
            "python": "/home/calvin/mambaforge/envs/rmg_env/bin/python",
            "justMyCode": false,
            "args": ["${input:pickDir}/input.yml"]
        },
        {
            "name": "Python: ARC_Env",
            "type": "python",
            "request": "launch",
            "program": "~/Code/ARC/ARC.py",
            "console": "integratedTerminal",
            "python": "/home/calvin/mambaforge/envs/arc_env/bin/python",
            "justMyCode": false,
            "args": ["${input:pickDir}/input.yml"]
        },
        {
            "name": "Python: T3_Env",
            "type": "python",
            "request": "launch",
            "program": "~/Code/RMG-Py/rmg.py",
            "console": "integratedTerminal",
            "python": "/home/calvin/mambaforge/envs/t3_env/bin/python",
            "justMyCode": true,
            "args": ["-p","${input:pickDir}/input.py"]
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
                "fromFolder":{"fixed":"home/calvin/runs/"}
            }
        }
    ]
}
```