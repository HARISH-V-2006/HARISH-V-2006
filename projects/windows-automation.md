# Windows Automation

[Back to profile](../README.md)

**Python toolkit for controlled desktop actions**

I built this toolkit to preview and validate the actions in a Windows desktop workflow. It uses Windows UI Automation through pywinauto to resolve interface controls.

## How an action is handled

- The executor defaults to a dry run and validates file paths against its allowed scope.
- The UI resolver checks the intended control and its type. Ambiguous, missing, or unsupported targets stop the action.
- Tests cover path restrictions, action handling, and control resolution, including cases that should be rejected.

For example, when two controls match the same description, the toolkit reports the ambiguity so the caller can specify the intended control before trying again.

**Stack** · Python, pywinauto, Windows UI Automation
