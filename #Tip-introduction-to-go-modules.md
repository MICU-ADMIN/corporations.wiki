Step 1: Creating your project
To create a Go project, first, create a new directory.

$ mkdir my-project && cd my-project


Next, run go mod init <module-name> to initialize your go.mod project file.

Module naming scheme:
With the exception to the standard library, it is highly recommended your module name  is unique and url-like.
Most developers use the upstream URL to their git project as their module name. This is not required, but a good practice. This helps ensure that module name collisions are uncommon, and makes it possible for go get to to make your package available to others if you publish it.

Note: You do not need a Git repository setup and to exist on a remote (i.e Github) in order to use that as your module name. It is simply convention.

Common Examples for your module name:
My github username is hhhapz and my project name is cool-project: github.com/hhhapz/cool-project
I run my own Gitea instance at gitea.hhhapz.io: gitea.hhhapz.io/hhhapz/cool-project
I don't plan on using git, and I don't have a git account, and I just want to quickly create something: cool-project

Situation 3 pops up from time to time. In these cases, using such a name for your project is okay, as long as you understand the implications!

Common Issue 1: Correct directory?
One common issue is that your workspace directory in your editor, like VSCode is not set to the directory with the go.mod file.
The standard go language server (gopls) will expect such a file to be present in your root directory, and will most likely cause issues otherwise.

Common Issue 2: Restart your language server
A lot of the times, VSCode's Go plugin and gopls (and other editors too) can end up in a weird state. If you think everything is setup correctly, quickly restarting your editor/language server to make sure everything is synced up can help solve some issues. If you still see an error, continue reading. 

Step 2: Importing your packages
Firstly, before we continue, it is important to keep a few important concepts in mind:

All files in one directory are assumed to be part of the same package in Go.
If a directory has multiple files with different package names, you will run into issues.
To use a function or a variable from a file in the same package or directory, you do not need to import anything.
To use anything from any other package, regardless it be from your own project/module or a 3rd party one, you must import it.

With this information out of the way, the scheme to import a file goes like this for files from your own package:

import "<module-name>"
import "<module-name>/path/to/directory/from/root"

Examples:
Given the following file structure and a module name of github.com/hhhapz/cool-project:
/cool-project
├── client
│   ├── client.go
│   ├── command
│   │   └── command.go
│   └── user.go
├── config.go
├── go.mod
├── main.go
└── server
    ├── options.go
    └── server.go


To use something from config.go in main.go: You do not need to import anything.
To use something from client.go or user.go: github.com/hhhapz/cool-project/client
To use something from command.go: github.com/hhhapz/cool-project/client/command
To use something from server.go or options.go: github.com/hhhapz/cool-project/server

Common Issue 3: Stuff from my main package in other files isn't being recognized
When compiling a Go program, the main package is special. As already mentioned, it cannot be imported.
However, because there are no explicit imports, you must list all files in the main package or specify the directory of the main package.

In the above file structure, Running go run ./main.go will not work. You must do either of the two options instead:
$ go run main.go config.go # specify all files in the main package
$ go run . # specify the directory of the main package
