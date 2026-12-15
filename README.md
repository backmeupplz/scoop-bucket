# Plaintext for Scoop

[Plaintext](https://getplaintext.org) is an open-source password manager that encrypts your vaults on your own devices, with post-quantum cryptography, before anything reaches a server. This bucket holds the Windows app and the command line:

```powershell
scoop bucket add plaintext https://github.com/backmeupplz/scoop-bucket
scoop install plaintext/plaintext-desktop   # the app, in the Start menu as Plaintext
scoop install plaintext/plaintext           # the command line, `plaintext`
```

Each release of [backmeupplz/plaintext](https://github.com/backmeupplz/plaintext) updates the manifests here from its `packaging/scoop`, so `scoop update` picks up new versions. Report problems at https://github.com/backmeupplz/plaintext/issues.
