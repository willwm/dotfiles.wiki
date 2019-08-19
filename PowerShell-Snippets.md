[GetEnabledWindowsFeatures.ps1](https://gist.github.com/willwm/1003f549aaffbc814aa7ff703684dc53)
```powershell
# Get all enabled Windows Features, sorted by FeatureName
Get-WindowsOptionalFeature -Online | Where-Object State -eq "Enabled" | Sort-Object -Property "FeatureName" | Foreach { $_.FeatureName }
```

[Find-TextInFiles.ps1](https://gist.github.com/willwm/4eee9f93e223229a60268808b4da4acc)
```powershell
# https://win32.io/posts/How-To-Find-Text-PowerShell
Get-ChildItem "C:\path\to\folder"  -recurse | Where-Object { (Get-Content $_) -like '*TextToFind*' } | Select-Object { $_.FullName } 

# ...as a function:
function Find-TextInFiles($searchPath, $text) {
  Get-ChildItem $searchPath -recurse | Where-Object { (Get-Content $_) -like '*$text*' } | Select-Object { $_.FullName } 
}
```