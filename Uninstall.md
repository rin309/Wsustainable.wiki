
# 1.PowerShell からアンインストールする
```
Set-ExecutionPolicy Unrestricted -Scope Process -Force
Import-Module PowerShellGet
Uninstall-Module Wsustainable
```
 
# 2.タスクを削除する

タスクスケジューラーを開き、"Optimize-WsusContents" (初期値) を削除する

# 3.保存された設定とログを削除する

- C:\ProgramData\Wsustainable (初期値) を削除する


