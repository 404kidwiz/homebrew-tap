# 404kidwiz Homebrew tap

This tap packages [claude-openrouter](Formula/claude-openrouter.rb), a shell launcher for running Claude Code through OpenRouter. The formula installs the launcher and shell completions and declares Bash as a dependency.

## Install and verify

With Homebrew installed, use the fully qualified formula name.

```sh
brew install 404kidwiz/tap/claude-openrouter
claude-openrouter --version
```

The version command should print the installed launcher version. To check the same behavior with Homebrew, run `brew test 404kidwiz/tap/claude-openrouter`.

## Configure the launcher

Run `claude-openrouter --setup` when you are ready to configure OpenRouter. Enter the key in the local setup prompt and keep it out of shell commands, repository files and issues.

For launcher usage and release notes, see the [upstream project](https://github.com/404kidwiz/claude-openrouter-router). Changes to installation, completions and the version check belong in the formula here.
