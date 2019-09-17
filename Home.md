Welcome to the ngdesktoputils wiki!

This wiki provides comprehensive documentation for using the **ngdesktoputils** web-service.

# Getting Started
First import the service using one of the release [binaries](https://github.com/Servoy/ngdesktoputils/releases) or via Servoy's Web Package Manager.

# Example Usage

# API Documentation 

## Method Summary
### exit
This will close the NGDesktop main application. Make sure to application.exit() first to also close the client before closing the desktop application.

### executeCommand
Executes a command async, the server side call will not block on this call.

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
program | string | Name of program to execute (i.e "cmd.exe") | Required
args | array | Array of arguments to pass to program | Optional

### executeCommandSync
This executes a command async and return the result of the stdout. This will also call reject when a error happens so the call will error out. (will not return correct).

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
program | string | Name of program to execute (i.e "cmd.exe") | Required
args | array | Array of arguments to pass to program | Optional
