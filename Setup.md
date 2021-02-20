### Requirements

You'll require:
- PowerShell
- Git
- A GitHub personal access token

### Setting the tool up

Once you've got basic environment ready:

1. Installing the PSAdvantage module  

Simply run the command to get your setup up and running:

```powershell
Install-Module -Name PSAdvantage
```

2. Setup the access token

Copy the access token from GitHub and paste it in the `AccessToken` value [Line 2 in `config.ps1`](https://github.com/dfinke/PSAdvantage/blob/master/config.ps1#L2). It should look like:

```powershell
@{
    AccessToken = '234234bc234245345a1232342345b5989cba989000a'
}
```

3. That's it you're all set!

Now, take a look at the [Usage](Usage) section for more info on how to use this tool.