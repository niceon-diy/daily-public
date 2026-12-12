```powershell
$dir = "$env:USERPROFILE\.local\bin"
$p = [Environment]::GetEnvironmentVariable('Path', 'User')
if (($p -split ';') -notcontains $dir) {
    [Environment]::SetEnvironmentVariable('Path', (($p, $dir | Where-Object { $_ }) -join ';'), 'User')
}
```
