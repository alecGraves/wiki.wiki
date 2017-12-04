## Enabling Custom Configuration
1. ```New-Item -path $profile -type file –force```
2. ```Set-ExecutionPolicy remoteSigned```
3. Set up Aliases in the file:

    ```C:\Users\<your-username>\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1"```

## An example of my Microsoft.PowerShell_profile.ps1:
```PowerShell
# Most importantly:
$shell.BackgroundColor = "Black"
$shell.ForegroundColor = "Green"

# New start:
# docker run -itv "c:/users/alec/documents/source:/root" --name "xenial-main" ubuntu:xenial "bash"
New-Alias dev 'docker start -i "xenial-main"'
New-Alias devn 'docker exec -it "xenial-main" bash'

```
