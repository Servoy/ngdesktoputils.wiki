Welcome to the ngdesktoputils wiki!

This wiki provides comprehensive documentation for using the **ngdesktoputils** web-service.

# Getting Started
First import the service using one of the release [binaries](https://github.com/Servoy/ngdesktoputils/releases) or via Servoy's Web Package Manager.

# Example Usage

# API Documentation 

## Method Summary
### exit
This will close the NGDesktop main application. Be sure to call this and after call application.exit() to close also the client directly itself.

### executeCommand
Executes a command async, the server side call will not block on this call.

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
program | string | Name of program to execute (i.e "cmd.exe") | Required
args | array | Array of arguments to pass to program | Optional
