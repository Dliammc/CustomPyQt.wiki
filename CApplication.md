Create an application instance without the needing to use QApplication

## Example
```python
#no need to import sys.argv
app = CApplication()
app.exec()
```

## Arguments
| Argument                    | Value
| --------------------------- | -------------------------------------------------------------------------------------- |
| use_argv                    | boolean, decide weather application uses sys.argv, defaults to True                    |
| style                       | string, sets style of application ("Fusion", "Windows", "windowsvista", etc.)          |

