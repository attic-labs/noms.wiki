Random notes about working on noms:

## Filtering out vendor package from go commands

```
go test  `go list ./... | grep -v vendor`
```

## Recommended Chrome extensions

* Hides generated (Go) files from GitHub pull requests: [GitHub PR gen hider](https://chrome.google.com/webstore/detail/mhemmopgidccpkibohejfhlbkggdcmhf).

## Languages

* No shell scripts, please only use Python, JS, or Go.

## Style

* JS follows the [Airbnb Style Guide](https://github.com/airbnb/javascript)
* Go uses gofmt, advisable to hook into your editor
* Tag PRs with either "toward: #<bug>" or "fixes: #<bug>" to help establish context for why a change is happening