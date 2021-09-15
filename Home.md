Welcome to the **ngdesktoputils** wiki! This wiki provides comprehensive documentation to using the **ngdesktoputils** web service. This service works with the NGDesktop Client as a bridge to execute client side calls from Servoy.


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
This executes a command and returns the result of the stdout. This will also call reject when a error happens so the call will error out. (will not return correct). Try to use the async executeCommand if you do not want blocking io.

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
program | string | Name of program to execute (i.e "cmd.exe") | Required
args | array | Array of arguments to pass to program | Optional

### setClipboardContent
Write the specified text to the system's clipboard.

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
text | string | Text to be written in the clipboard | Required

### getClipboardContent
Return the system's clipboard as string.

### isNGDesktop
Return whether application is running as NGDesktop or not.

### printPDF
Prints a pdf document specified by path. Optionally, specify printer or unix print options (lp command) or windows print options(SumatraPDF).
Options are fully depending on operating system.
For details click here: [Unix/Linux](https://www.npmjs.com/package/pdf-to-printer) / [Windows](https://www.sumatrapdfreader.org/docs/Command-line-arguments) - command line arguments

**Params**

Type | Name | Summary | Required
--- | --- | --- | ---
path | string | PDF to be printed | Required
options | string | Printer name or Unix options (lp command) or windows options (SumatraPDF) | Optional

### getPrinters
Returns installed printers on local machine.

### getDefaultPrinter
Returns default printer on local machine.






