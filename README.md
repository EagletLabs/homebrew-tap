# EagletLabs Homebrew tap

Install [Kubedog](https://kubedog.eaglet.nl/) on an Apple silicon Mac.

```sh
brew install --cask eagletlabs/tap/kubedog-app
```

For the terminal command on Apple silicon or Linux (x86-64 and ARM64), use `brew install eagletlabs/tap/kubedog`.

Already using `pezzking/tap`? Keep your existing installation. Both taps receive the same releases. Use `brew update`, then `brew upgrade --cask kubedog-app` for the app or `brew upgrade kubedog` for the command. If both taps are present, use the full formula name, such as `brew upgrade pezzking/tap/kubedog` for the original tap.

If Homebrew requests trust, review the [cask](Casks/kubedog-app.rb) or [formula](Formula/kubedog.rb) and trust only the package you intend to install with `brew trust --cask eagletlabs/tap/kubedog-app` or `brew trust --formula eagletlabs/tap/kubedog`. Then repeat the install command.
