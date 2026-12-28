# Plaintext for Scoop

[Plaintext](https://getplaintext.org) is an open-source password manager that encrypts your vaults on your own devices, with post-quantum cryptography, before anything reaches a server. This bucket holds the Windows app and the command line:

```powershell
scoop bucket add plaintext https://github.com/backmeupplz/scoop-bucket
scoop install plaintext/plaintext-desktop   # the app, in the Start menu as Plaintext
scoop install plaintext/plaintext           # the command line, `plaintext`
```

Each release of [backmeupplz/plaintext](https://github.com/backmeupplz/plaintext) updates the manifests here from its `packaging/scoop`, so `scoop update` picks up new versions. Report problems at https://github.com/backmeupplz/plaintext/issues.

It also has [Riftdoor](https://riftdoor.com), a private network for all your devices, which [its own README](https://github.com/backmeupplz/riftdoor#packages) explains:

```powershell
scoop bucket add riftdoor https://github.com/backmeupplz/scoop-bucket
scoop install riftdoor/riftdoor
```
