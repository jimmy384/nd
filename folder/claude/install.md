

```
claude-windows-offline/
├── packages/
│   ├── claude-code.tgz
│   └── claude-code-win32-x64.tgz
├── npm-cache/
└── install.ps1
```

```powershell
$env:npm_config_cache = "D:\claude-windows-offline\npm-cache"

npm install -g --offline `
  "D:\claude-windows-offline\packages\claude-code.tgz"
```
