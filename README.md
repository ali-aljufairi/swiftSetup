# SwiftSetup

SwiftSetup is a Go terminal app for setting up a server. It lets you select an installation profile, add tools, and configure shell aliases.

## Build locally

From the repository root, run `go build ./cmd/swiftSetup` with Go installed.

Review the [profile installer](internal/profile/profile.go) and [shell configuration](internal/shell/shell.go) before running the app. Selecting a profile can install packages and change your shell settings.

The [entry point](cmd/swiftSetup/main.go) handles the interactive menu. The [tool registry](pkg/tool/tool.go) handles custom tools.
