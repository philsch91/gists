# Visual Studio Code

## Files
```
# Linux
ls -lah $(which code) # /usr/bin/code
ls -lah /usr/bin/code
ls -lah /usr/share/code/
ls -lah /usr/share/code/code
ls -lah /usr/share/code/bin/code
ls -lah /home/<username>/.config/Code/
ps -ef | grep /usr/share/code | less
# macOS
ls -lah /usr/local/bin/code
ls -lah $(which codium)
ls -lah /usr/local/bin/codium
# Windows
$HOME\AppData\Local\Programs\Microsoft VS Code
# Windows via Intune
C:\Program Files\Microsoft VS Code\bin\code
C:\Program Files\Microsoft VS Code\bin\code.cmd
```

## Variables
```
# environment variables
echo $DBUS_SESSION_BUS_ADDRESS
echo $XDG_CURRENT_DESKTOP
# export XDG_CURRENT_DESKTOP=GNOME
export NODE_EXTRA_CA_CERTS=/etc/ssl/certs/ca-certificates.crt
```

## Commands
```
code --version|-v
# start
code --ignore-certificate-errors [-n(new window)] .|/path/to/folder|[/path/to/]file.txt
code --list-extensions --show-versions --ignore-certificate-errors

# start verbose
code --ignore-certificate-errors [--password-store="gnome-libsecret|kwallet5|basic"] --verbose --vmodule="*/components/os_crypt/*=1" . > /tmp/vscode-output.log 2>&1 &
```

## VSX Extensions
```
F1 > <extension-name> : <command>
F1 > Extensions: Install VSIX...
F1 > Preferences: Open User Settings Settings
F1 > Preferences: Open User Settings Settings (JSON)
F1 > Developer: Reload Window
F1 > Network Proxy Test: Test Connection
F1 > Network Proxy Test: Show OS Certificates
F1 > Python: Select Interpreter
```

### AI extensions
- github.copilot-chat # formerly github.copilot
- continue.continue # https://open-vsx.org/extension/Continue/continue
- visualstudioexptteam.vscodeintellicode # replaced by github.copilot-chat
- visualstudioexptteam.intellicode-api-usage-examples # replaced by github.copilot-chat
### Java extensions
- vscjava.vscode-java-pack
- vscjava.vscode-gradle
- vscjava.vscode-java-upgrade # replaced by vscjava.migrate-java-to-azure
- vscjava.migrate-java-to-azure
- madhavd1.javadoc-tools
### CPP extensions
- ms-vscode.cpptools-extension-pack
- ms-vscode.makefile-tools
### dotnet extensions
- ms-dotnettools.vscode-dotnet-modernize # replaced by ms-dotnettools.upgrade-agent
- ms-dotnettools.upgrade-agent
### Python extensions
- ms-python.python
- ms-python.vscode-pylance
- ms-python.debugpy
- ms-python.vscode-python-envs
### PowerShell extensions
- ms-vscode.powershell
- ms-vscode-remote.remote-wsl
### Kubernetes extensions
- ms-kubernetes-tools.vscode-kubernetes-tools
### File format extensions
- redhat.vscode-yaml
- redhat.vscode-xml
### Additional extensions
- cschlosser.doxdocgen
- marlon407.code-groovy
- yzhang.markdown-all-in-one
- yzane.markdown-pdf # F1 -> Markdown PDF: Export
- cliffordfajardo.hightlight-selections-vscode
- gerane.theme-flatlandmonokai
- humao.rest-client

## App Settings
```
# Windows
$HOME\AppData\Roaming\Code\settings.json
```

## User Settings
```
# Linux
$HOME/.config/Code/User/settings.json
$HOME/.config/VSCodium/User/settings.json
# macOS
$HOME/Library/Application\ Support/Code/User/settings.json
$HOME/Library/Application\ Support/VSCodium/User/settings.json
# Windows
/c/Users/<username>/AppData/Roaming/Code/User/settings.json
/c/Users/<username>/AppData/Roaming/VSCodium/User/settings.json
```

## Workspace Settings
```
<dir>/.vscode/settings.json
```

## settings.json
```
{
    "update.mode": "none",
    "update.enableWindowsBackgroundUpdates": false,
    "files.eol": "\n",
    "files.exclude": {
        "**/.classpath": true,
        "**/.project": true,
        "**/.settings": true,
        "**/.factorypath": true
    },
    "files.autoRefresh": true,
    "files.watcherExclude": {
        "**/.git/objects/**": true,
        "**/.git/subtree-cache/**": true,
        "**/node_modules/**": true
    },
    "editor.detectIndentation": false,
    "editor.insertSpaces": false,
    "editor.tabSize": 4,
    "editor.indentSize": 4,
    "editor.indentSize.alt": "tabSize",
    "editor.suggestSelection": "first",
    "editor.renderControlCharacters": false,
    "editor.selectionHighlight": false,
    "editor.occurrencesHighlight": "off",
    "editor.occurrencesHighlight.alt": "singleFile|multiFile",
    "git.autorefresh": true,
    "workbench.colorTheme": "Flatland Monokai",
    "github.copilot.chat.githubMcpServer.enabled": true,
    "github.copilot.nextEditSuggestions.enabled":  true,
    "python.analysis.typeCheckingMode":  "standard",
    "python.createEnvironment.trigger":  "off",
    "chat.tools.urls.autoApprove": {
        "https://code.visualstudio.com": true,
        "https://github.com/microsoft/vscode/wiki/*": true
    },
    "mcp": {
        "servers": {
            "atlassian-jira-mcp-server": {
                "type": "stdio",
                "command_win": "C:\\dev\\python-venv\\Scripts\\python.exe",
                "command": "/mnt/c/dev/python-venv/bin/python",
                "args_win": [
                    "C:\\dev\\python-tests\\test-atlassian-jira-mcp-server.py"
                ],
                "args": [
                    "/mnt/c/dev/python-tests/test-atlassian-jira-mcp-server.py"
                ]
                "env": {
                    "JIRA_CA_BUNDLE": "C:\\Users\\<username>\\Desktop\\Root-CA.cer",
                    "JIRA_BASE_URL": "<jira-base-url>",
                    "JIRA_BEARER_TOKEN": "<jira-token>"
                }
            }
        }
    }
}
```

## VS Code MCP Config
```
# Windows
# $HOME/AppData/Roaming/Code/User/mcp.json
# Linux
# $HOME/.config/Code/User/mcp.json

{
    "servers": {
        "atlassian-confluence-mcp-server": {
            "type": "stdio",
            "command": "uv",
            "args": [
                "run",
                "/mnt/c/dev/python-tests/test-atlassian-confluence-mcp-server.py"
            ],
            "env": {
                "CONFLUENCE_CA_BUNDLE": "/home/<username>/Root-CA.pem",
                "CONFLUENCE_BASE_URL": "<confluence-base-url>",
                "CONFLUENCE_BEARER_TOKEN": "<confluence-token>"
            }
        },
        "atlassian-jira-mcp-server": {
            "type": "stdio",
            "command": "C:\\dev\\python-venv\\Scripts\\python.exe",
            "args": [
                "C:\\dev\\python-tests\\test-atlassian-jira-mcp-server.py"
            ],
            "env": {
                "JIRA_CA_BUNDLE": "C:\\Users\\<username>\\Desktop\\Root-CA.cer",
                "JIRA_BASE_URL": "<jira-base-url>",
                "JIRA_BEARER_TOKEN": "<jira-token>"
            }
        }
    }
}
```

## Session Workspace Storage
```
# Linux
ls -laht $HOME/.config/Code/User/workspaceStorage/ # ordered by last modified date
ls -laht $HOME/.config/Code/User/workspaceStorage/<session-id>/
ls -laht $HOME/.config/Code/User/workspaceStorage/<session-id>/state.vscdb
ls -laht $HOME/.config/Code/User/workspaceStorage/<session-id>/chatSessions
find $HOME/.config/Code/User/workspaceStorage/ -type f \( -name "*.json" -o -name "*.jsonl" \) -path "*/chatSessions/*" -print0 | xargs -0 grep -i "<search-string>"
# Windows
dir C:\Users\<username>\AppData\Roaming\Code\User\workspaceStorage\<session-id>
dir C:\Users\<username>\AppData\Roaming\Code\User\workspaceStorage\<session-id>\state.vscdb
```

## github.copilot-chat
```
# memory-tool
~/.config/Code/User/workspaceStorage/<session-id>/GitHub.copilot-chat/memory-tool/memories/repo/<class>_<method>_<yyyy-mm-dd>.md
Tool `manage_todo_list` (`functions.manage_todo_list` API) tracks and updates the todos.
```

### github.copilot-chat + ollama
```
VSCode >= 1.113
github.copilot-chat >= 0.41.0
Ollama >= v0.18.3
```

## vscode-java

### vscode-java settings
```
{
    "java.jdt.ls.java.home": "/usr/lib/jvm/java-21-openjdk-amd64",
    "java.jdt.ls.java.home.win": "C:\\Program Files\\Java\\jdk-21.0.12.8",
    "java.jdt.ls.vmargs": "",
    "java.autobuild.enabled": false,
    "java.semanticHighlighting.enabled": true,
    "java.configuration.runtimes": [
        {
          "name": "JavaSE-21",
          "path": "/usr/lib/jvm/java-21-openjdk-amd64",
          "default": true
        },
        {
          "name": "JavaSE-25",
          "path": "/usr/lib/jvm/java-25-openjdk-amd64"
        }
    ],
    "java.configuration.runtimes.win": [
        {
            "name": "JavaSE-21",
            "path": "C:\\Program Files\\Java\\jdk-21.0.12.8",
            "default": true
        }
    ],
    "java.configuration.checkProjectSettingsExclusions": false,
    "java.configuration.updateBuildConfiguration": "automatic",
    "java.configuration.updateBuildConfiguration_alt": "interactive",
    "java.configuration.maven.userSettings": "/home/a4938/.m2/settings.xml",
    "java.maven.downloadSources": true,
    "java.compile.nullAnalysis.mode": "automatic",
    "java.project.sourcePaths": [
        "src/main/java",
        "/tmp/<artifact>-generated-sources/protobuf/java",
        "/tmp/<artifact>-generated-sources/protobuf/grpc-java"
    ],
    "maven.executable.path": "/usr/bin/mvn"
}
```

### vscode-java commands
```
Java: Clean Java Language Server Workspace # reimport project for Ctrl+click
Java: Import Java Projects into Workspace
Java: Open Java Language Server Log File
Java: Update Project Source Attachment
Java: Update Project Configuration
Developer: Reload Window # reload extension host, java.configuration.runtimes and java.jdt.ls.java.home
```

## vscode-dotnet-runtime
```
{
    "dotnetAcquisitionExtension.existingDotnetPath": [
        {
            "extensionId": "ms-dotnettools.csdevkit",
            "path": "C:\\Program Files\\dotnet\\dotnet.exe"
        },
        {
            "extensionId": "ms-dotnettools.vscodeintellicode-csharp",
            "path": "C:\\Program Files\\dotnet\\dotnet.exe"
        },
        {
            "extensionId": "ms-dotnettools.csharp",
            "path": "C:\\Program Files\\dotnet\\dotnet.exe"
        },
        {
            "extensionId": "ms-dotnettools.vscode-dotnet-runtime",
            "path": "C:\\Program Files\\dotnet\\dotnet.exe"
        }
    ],
    "dotnetAcquisitionExtension.installTimeoutValue": 180
}
```

## ms-python.python
```
.venv/
├── pyvenv.cfg
├── bin/
│   ├── python
│   └── pip
└── lib/
    └── python3.12/
        └── site-packages/
            └── <package-name>
                └── <class-name>.py

F1 > Python: Select Interpreter > .venv/bin/python
F1 > Developer: Reload Window

# 1. python.envFile in settings.json
# 2. envFile in launch.json
# 3. env in launch.json

1. <dir>/.vscode/settings.json
{
    "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python",
    "python.defaultInterpreterPath2": "/mnt/c/dev/app-python-venv/bin/python",
    "python.analysis.extraPaths": ["${workspaceFolder}/.venv/lib/python3.12/site-packages"],
    "python.terminal.useEnvFile": true,
    "python.envFile": "${workspaceFolder}/.env"
}

2. <dir>/.vscode/launch.json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug API Server",
            "type": "debugpy",
            "request": "launch",
            "env": {
                "BASIC_AUTH_CREDENTIALS": "user:pwd",
                "JWT_SECRET_KEY": "mySecretKey"
            },
            "program": "${workspaceFolder}/api_server.py",
            "console": "integratedTerminal"
        },
        {
            "name": "Debug API Server 2",
            "type": "debugpy",
            "request": "launch",
            "envFile": "${workspaceFolder}/.env",
            "env": {
                "JWT_SECRET_KEY": "mySecretKey"
            },
            "program": "${workspaceFolder}/api_server.py",
            "console": "integratedTerminal"
        }
    ]
}
```

## Logs
```
# Linux
find $HOME/.config/Code/logs -type f -name "*.log" -print0 | xargs -0 grep -i "<search-string>"
# Windows
C:\Users\<username>\AppData\Roaming\Code\logs\20260603T075457\window1
find $HOME/AppData/Roaming/Code/logs/ -type f -name "*copilot-chat*.log" -print0 | xargs -0 grep -i "error"
```

## Keys
```
# select multiple lines
Win: Ctrl+Alt+Arrow
Linux: Shift+Alt+Arrow
```

## launch.json
```
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "ng serve",
      "type": "msedge",
      "request": "launch",
      "preLaunchTask": "npm: start",
      "url": "http://localhost:4200/"
    },
    {
      "name": "ng test",
      "type": "msedge",
      "request": "launch",
      "preLaunchTask": "npm: test",
      "url": "http://localhost:9876/debug.html"
    },
    {
      "name": "npm run ng -- serve",
      "type": "node",
      "request": "launch",
      "runtimeExecutable": "npm",
      "runtimeArgs": ["run", "ng", "--", "serve", "--poll=2000"],
      "cwd": "${workspaceFolder}",
      "console": "integratedTerminal"
    }
  ]
}
```
