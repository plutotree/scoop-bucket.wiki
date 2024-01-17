Here is a simple example, but in mind that some data will be **lossed** if you stop process in force.
```json
{
    "pre_uninstall": [
        "if (Get-Process -Name \"wemeetapp\" -Erroraction SilentlyContinue) {Stop-Process -Name \"wemeetapp\"}"
    ]
}
```
