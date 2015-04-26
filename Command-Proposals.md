The goal here is NOT to produce a cmdlet for each git command, but rather to map conceptual tasks to PowerShell commands, with the intention of getting a reasonable interface to git which speaks objects!

The important nouns are: Repository (repo, rp), Branch (b), Item (i), Remote (rm), Stash (st) ...


| Git Command | PowerShell cmdlets  | Task             | Alias?
|-------------|---------------------|------------------|-------
| log         | Get-Log             | Show commit logs | log
| status      | Get-Status          | Show the working tree status | status
| init        | New-Repository      | Create an empty Git repository or reinitialize an existing one | nr    |
| clone       | Copy-Repository     | cpr   |
| branch (-a)| Get-Branch       | gb    |
| checkout | Set-Branch         | sb    |
|          | New-Branch         | nb    |
| add      | Add-Item           | ai    |
| commit   | Checkpoint-Branch  | cb    |
| merge    | Merge-Branch       | mb    |
| filter-branch | Update-Branch | ub    |
| reset    | Reset-Item         | rsi   |
| rm       | Remove-Item 	| rmgi  |
| mv       | Move-Item          | mvi   |
| push     | Push-Branch        | pb    |
| config   | Get-Configuration  | gcfg  |
|          | Set-Configuration 	| scfg  |
| difftool | Compare-Item       | difftool |
| stash    | Push-Stash         | pushg |
| stash apply | Pop-Stash       | popg  |
| tag      | New-Tag            | ntg   |
|          | Get-Tag            | gtg   |
| fetch    | Update-Remote      | urm   |
| pull     | Update-Branch      | ub    |
| remote add | New-Remote       | nr    |
| remote   | Get-Remote 	| ggr   |
| rebase   |
| cherry-pick | Import-Commit | ipcm |
| blame       | Get-Blame     | |


## Additional commands I haven't put enough thought into.

These commands (and their options) need to be mapped properly to TASKS 

    submodule
    format-patch
    bisect
    gc
    show *
    shortlog *
    describe *
    reflog
    am
    apply
    send-email
    request-pull
    svn
    fast-import
    clean
    fsck
    instaweb
    archive
    daemon
    update-server-info
