Here is a simple example:
```json
{
    "pre_uninstall": [
        "if (Get-Process -Name \"wemeetapp\" -Erroraction SilentlyContinue) {Stop-Process -Name \"wemeetapp\"}"
    ]
}
```
