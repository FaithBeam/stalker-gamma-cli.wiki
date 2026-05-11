## Install failed! Error expanding from <GIT_REPO_NAME> Repo

Example exception:

```
Install failed! Error expanding from <GIT_REPO_NAME>
Url: https://github.com/Grokitach/gamma_setup
Branch: main
Download Path: /home/YOURUSERNAME/gamma/cache/<GIT_REPO_NAME>.git
Destination Dir: /home/YOURUSERNAME/gamma/gamma/mods
Exception Message: incorrect data check
```

Solution:

1) Delete `/home/YOURUSERNAME/gamma/cache/<GIT_REPO_NAME>.git`
2) Run `full-install`