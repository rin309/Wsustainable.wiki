### 現在プレビュー版として公開しているため、全機能は実装されていません。また、仕様を大きく変更する可能性があるため、本番環境に組み込まないでください。
また、更新機能は搭載されていないため、既存バージョンからのアップグレードも本ページのインストール手順と同様となります。

- インストールには PowerShell を使用します。
- インターネット接続があることが大前提の設計としていますが、技術的にはオフラインからもインストールできるようです。
- 今まで PowerShellGet を使用していなかった環境にてインストールをした場合、`AllowPrerelease` に関するエラーが表示されることがあります。PowerShellを再起動し、再度 `Install-Module -Name Wsustainable -Repository PSGallery -AllowClobber -AllowPrerelease | Out-Null` を実行することによりインストール可能です。
<img width="876" alt="Install-Module : パラメーター名 'AllowPrerelease' に一致するパラメーターが見つかりません。" src="https://github.com/rin309/Wsustainable/assets/760251/445b8434-de45-4fc1-9a6e-015f181d3055">

```
Install-Module : パラメーター名 'AllowPrerelease' に一致するパラメーターが見つかりません。
発生場所 行:1 文字:71
+ ... tainable -Repository PSGallery -AllowClobber -AllowPrerelease | Out-N ...
+                                                  ~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidArgument: (:) [Install-Module]、ParameterBindingException
    + FullyQualifiedErrorId : NamedParameterNotFound,Install-Module
```

# 想定している動作環境 (テストをした環境ではありません。自己責任にて利用してください。)
- Windows Server 2019
- Windows Server 2022
- Windows Server 2025


# インターネット接続あり (推奨)
```
Set-ExecutionPolicy Unrestricted -Scope Process -Force
[Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor [Net.SecurityProtocolType]::Tls12
Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force | Out-Null
If (@(Get-PackageSource | Where-Object Name -eq nuget.org).Count -eq 0){
    Import-PackageProvider -Name NuGet
    Register-PackageSource -Name nuget.org -ProviderName NuGet -Location https://api.nuget.org/v3/index.json
}
Install-Module -Name PowerShellGet -RequiredVersion 2.2.5 -AllowClobber -Force | Out-Null
If (@(Get-PackageSource | Where-Object Name -eq PSGallery).Count -eq 0){
    Register-PSRepository -Default
}
Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
Install-Module -Name SqlServer -Repository PSGallery -AllowClobber -Force | Out-Null
Get-InstalledModule | Where-Object Name -eq Wsustainable | Uninstall-Module -Force | Out-Null
Install-Module -Name Wsustainable -Repository PSGallery -AllowClobber -AllowPrerelease -Force | Out-Null

Install-WindowsFeature FS-Resource-Manager -IncludeManagementTools
# ↑ FS-Resource-Manager は Show-WsustainableSettings のウィザード途中でもインストールできますが、事前にインストールしておくとスムーズです
```
```  
#↑現在プレリリース版のみ公開しているため、AllowPrerelease スイッチを有効にしている
#Install-Module -Name Wsustainable | Out-Null
```

# インターネット接続なし (非推奨)
1. 下記いずれかの方法にて Microsoft.PackageManagement.NuGetProvider.dll (2.8.5.208) を入手し、インストール先のサーバーにて %ProgramFiles%\PackageManagement\ProviderAssemblies\nuget\2.8.5.208\ に配置
- https://learn.microsoft.com/ja-jp/powershell/gallery/how-to/getting-support/bootstrapping-nuget?view=powershellget-3.x#manually-bootstrapping-the-nuget-provider-on-a-machine-that-is-not-connected-to-the-internet
- https://stackoverflow.com/questions/58349992/how-do-i-install-the-nuget-provider-for-powershell-on-a-offline-machine
2. 下記 URL から "Manual Download" の "Download the raw nupkg file" を押す
- https://www.powershellgallery.com/packages/PowerShellGet/2.2.5
- https://www.powershellgallery.com/packages/PackageManagement/1.4.8.1
- https://www.powershellgallery.com/packages/SqlServer/
- https://www.powershellgallery.com/packages/Wsustainable/
3. 各ファイルについて、セキュリティ項目の "許可する" にチェックをいれて "OK" を押す
4. インストール先のサーバーにて C:\LocalPkg フォルダーを作成し、各 nupkg ファイルを配置
5. 下記 PowerShell コマンドを実行

```
Set-ExecutionPolicy Unrestricted -Scope Process -Force
Register-PSRepository -Name LocalPackages -SourceLocation C:\LocalPkg  -InstallationPolicy Trusted
Install-Module -Name PackageManagement -Force -Repository LocalPackages | Out-Null
Install-Module -Name PowerShellGet -Force -Repository LocalPackages | Out-Null
Install-Module -Name SqlServer -Repository LocalPackages | Out-Null
Get-InstalledModule | Where-Object Name -eq Wsustainable | Uninstall-Module -Force | Out-Null
Install-Module -Name Wsustainable -Repository LocalPackages | Out-Null

Install-WindowsFeature FS-Resource-Manager -IncludeManagementTools
# ↑ FS-Resource-Manager は Show-WsustainableSettings のウィザード途中でもインストールできますが、事前にインストールしておくとスムーズです
```