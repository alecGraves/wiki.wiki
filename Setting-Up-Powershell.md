## Enabling Custom Configuration
1. ```New-Item -path $profile -type file –force```
2. open pse as administrator and run:
    1. ```Set-ExecutionPolicy remoteSigned```
    2. ```Set-Service beep -StartupType disabled # kill the beeps```
3. Set up Aliases in the file:

    ```C:\Users\<your-username>\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1"```

## An example of my Microsoft.PowerShell_profile.ps1:
```PowerShell
# Most importantly:
#$shell.BackgroundColor = "Black" # old command, does not work on newest powershell
#$shell.ForegroundColor = "Green" # old command, does not work on newest powershell
[console]::ForegroundColor = "Green"
[console]::BackgroundColor = "black"
clear

# New start:
# docker run -itv "c:/users/alec/documents/source:/root" --name "xenial-main" ubuntu:xenial "bash"
New-Alias dev 'docker start -i "xenial-main"'
New-Alias devn 'docker exec -it "xenial-main" bash'

```

## Linux installation
1. install ```snapd```
    1.  (debian) su
    2.  (debian) apt install snapd
2. ```sudo snap install powershell-preview --classic```
3. ```pwsh```

## Setting Environment Vars:
```PowerShell
$ENV:Var_Name="value"
```