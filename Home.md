Documentation for **Quinjet**: the command line reference and the longer guides, generated from the `docs/` directory of the main repository. Edit the docs in the repo, these pages are overwritten on every push to `main`.

`quinjet` with no verb opens the terminal interface. Every operation that interface performs is also a verb, and `quinjet --help` lists them all.

## CLI reference

- [Overview](CLI)
- [Getting Started](CLI-Getting-Started)
- [Conventions](CLI-Conventions)
- [TUI](CLI-TUI)
- [Repository](CLI-Repository): [Status](CLI-Repository-Status), [Diff](CLI-Repository-Diff), [Log](CLI-Repository-Log), [Show](CLI-Repository-Show), [Search](CLI-Repository-Search)
- [Changes](CLI-Changes): [Stage](CLI-Changes-Stage), [Unstage](CLI-Changes-Unstage), [Discard](CLI-Changes-Discard), [Remove](CLI-Changes-Remove), [Commit](CLI-Changes-Commit), [Resolve](CLI-Changes-Resolve), [Cherry Pick](CLI-Changes-Cherry-Pick), [Revert](CLI-Changes-Revert)
- [Remotes](CLI-Remotes): [Fetch](CLI-Remotes-Fetch), [Pull](CLI-Remotes-Pull), [Push](CLI-Remotes-Push), [Sync](CLI-Remotes-Sync), [Repos](CLI-Remotes-Repos)
- [Branch](CLI-Branch): [List](CLI-Branch-List), [Switch](CLI-Branch-Switch), [Create](CLI-Branch-Create), [Rename](CLI-Branch-Rename), [Delete](CLI-Branch-Delete), [Compare](CLI-Branch-Compare)
- [Stash](CLI-Stash): [List](CLI-Stash-List), [Push](CLI-Stash-Push), [Apply](CLI-Stash-Apply), [Pop](CLI-Stash-Pop), [Drop](CLI-Stash-Drop), [Clear](CLI-Stash-Clear), [Show](CLI-Stash-Show)
- [Pull Request](CLI-Pull-Request): [View](CLI-Pull-Request-View), [Commits](CLI-Pull-Request-Commits), [Files](CLI-Pull-Request-Files), [Diff](CLI-Pull-Request-Diff), [Conversation](CLI-Pull-Request-Conversation), [Checks](CLI-Pull-Request-Checks), [Logs](CLI-Pull-Request-Logs), [Open](CLI-Pull-Request-Open), [Merge](CLI-Pull-Request-Merge), [Admin Merge](CLI-Pull-Request-Admin-Merge), [Auto Merge](CLI-Pull-Request-Auto-Merge), [Disable Auto Merge](CLI-Pull-Request-Disable-Auto-Merge), [Dequeue](CLI-Pull-Request-Dequeue), [Ready](CLI-Pull-Request-Ready), [Draft](CLI-Pull-Request-Draft), [Review](CLI-Pull-Request-Review), [Reviews](CLI-Pull-Request-Reviews), [Comment](CLI-Pull-Request-Comment), [Edit Last Comment](CLI-Pull-Request-Edit-Last-Comment), [Delete Last Comment](CLI-Pull-Request-Delete-Last-Comment), [Edit](CLI-Pull-Request-Edit), [Update Branch](CLI-Pull-Request-Update-Branch), [Lock](CLI-Pull-Request-Lock), [Unlock](CLI-Pull-Request-Unlock), [Subscribe](CLI-Pull-Request-Subscribe), [Unsubscribe](CLI-Pull-Request-Unsubscribe), [Allow Maintainer Edits](CLI-Pull-Request-Allow-Maintainer-Edits), [Disallow Maintainer Edits](CLI-Pull-Request-Disallow-Maintainer-Edits), [Revert](CLI-Pull-Request-Revert), [Close](CLI-Pull-Request-Close), [Reopen](CLI-Pull-Request-Reopen)
- [Generated](CLI-Generated): [Completions](CLI-Generated-Completions), [Man](CLI-Generated-Man), [Capabilities](CLI-Generated-Capabilities)
- [Account](CLI-Account)
- [Ai](CLI-Ai)
- [Graft](CLI-Graft): [Start](CLI-Graft-Start), [Serve](CLI-Graft-Serve), [Module](CLI-Graft-Module), [Add](CLI-Graft-Add), [List](CLI-Graft-List), [Remove](CLI-Graft-Remove), [Tools](CLI-Graft-Tools), [Call](CLI-Graft-Call)
- [Mcp](CLI-Mcp): [Install](CLI-Mcp-Install)
- [Project](CLI-Project): [List](CLI-Project-List)
- [Remote](CLI-Remote): [List](CLI-Remote-List), [Forget](CLI-Remote-Forget)
- [Stack](CLI-Stack): [View](CLI-Stack-View), [Files](CLI-Stack-Files), [Diff](CLI-Stack-Diff), [Init](CLI-Stack-Init), [Add](CLI-Stack-Add), [Checkout](CLI-Stack-Checkout), [Modify](CLI-Stack-Modify), [Unstack](CLI-Stack-Unstack), [Link](CLI-Stack-Link), [Merge](CLI-Stack-Merge), [Push](CLI-Stack-Push), [Rebase](CLI-Stack-Rebase), [Submit](CLI-Stack-Submit), [Sync](CLI-Stack-Sync), [Bottom](CLI-Stack-Bottom), [Down](CLI-Stack-Down), [Top](CLI-Stack-Top), [Trunk](CLI-Stack-Trunk), [Up](CLI-Stack-Up)
- [Update](CLI-Update)
- [Worktree](CLI-Worktree): [List](CLI-Worktree-List)

## Guides

- [Apt](Guides-Apt)
- [Automation](Guides-Automation)
- [Edith](Guides-Edith)
- [Graftcode](Guides-Graftcode)
- [Graftcode Demo](Guides-Graftcode-Demo)
- [Homebrew](Guides-Homebrew)
- [Installation](Guides-Installation)
- [Performance and Safety](Guides-Performance-and-Safety)
- [Ppa](Guides-Ppa)
- [Release Performance](Guides-Release-Performance)
- [Snap](Guides-Snap)
- [Usage](Guides-Usage)
- [Watching CI](Guides-Watching-CI)
- [Winget](Guides-Winget)

## Optimization

- [Git Internals](Optimization-Git-Internals): [Object Model](Optimization-Git-Internals-Object-Model), [Packfiles and Deltas](Optimization-Git-Internals-Packfiles-and-Deltas), [Shallow and Partial Clone](Optimization-Git-Internals-Shallow-and-Partial-Clone), [Merge Bases and History](Optimization-Git-Internals-Merge-Bases-and-History), [Plumbing and Porcelain](Optimization-Git-Internals-Plumbing-and-Porcelain), [Refs Index and Worktrees](Optimization-Git-Internals-Refs-Index-and-Worktrees)
- [Diff](Optimization-Diff): [Pipeline](Optimization-Diff-Pipeline), [Algorithms](Optimization-Diff-Algorithms), [Intraline and Highlighting](Optimization-Diff-Intraline-and-Highlighting)
- [Github](Optimization-Github): [PR Workspace](Optimization-Github-PR-Workspace), [API Strategy](Optimization-Github-API-Strategy), [Caching](Optimization-Github-Caching), [Prefetch](Optimization-Github-Prefetch), [Conversation and Checks](Optimization-Github-Conversation-and-Checks)
- [Rendering](Optimization-Rendering): [Viewport](Optimization-Rendering-Viewport), [Progressive Loading](Optimization-Rendering-Progressive-Loading), [Concurrency](Optimization-Rendering-Concurrency)
- [Benchmarking](Optimization-Benchmarking)
- [Techniques](Optimization-Techniques)

## Rust practices

- [Overview](Practices)
- [Studies](Practices-Studies): [Rustdesk](Practices-Studies-Rustdesk), [Tauri](Practices-Studies-Tauri), [Deno](Practices-Studies-Deno), [Uv](Practices-Studies-Uv), [Zed](Practices-Studies-Zed), [Ripgrep](Practices-Studies-Ripgrep), [Alacritty](Practices-Studies-Alacritty), [Bat](Practices-Studies-Bat), [Starship](Practices-Studies-Starship), [Meilisearch](Practices-Studies-Meilisearch), [Ruff](Practices-Studies-Ruff), [Bevy](Practices-Studies-Bevy), [Helix](Practices-Studies-Helix), [Fd](Practices-Studies-Fd), [Nushell](Practices-Studies-Nushell), [Tokio](Practices-Studies-Tokio), [Gitui](Practices-Studies-Gitui), [Clap](Practices-Studies-Clap)
- [Patterns](Practices-Patterns): [Formatting and Style](Practices-Patterns-Formatting-and-Style), [Lints and Static Analysis](Practices-Patterns-Lints-and-Static-Analysis), [CI CD Patterns](Practices-Patterns-CI-CD-Patterns), [Project Structure](Practices-Patterns-Project-Structure), [Testing Strategies](Practices-Patterns-Testing-Strategies), [Error Handling and API Design](Practices-Patterns-Error-Handling-and-API-Design), [Rust Language Idioms](Practices-Patterns-Rust-Language-Idioms), [Dependencies Release Distribution](Practices-Patterns-Dependencies-Release-Distribution), [Documentation Practices](Practices-Patterns-Documentation-Practices)
- [Gap Analysis](Practices-Gap-Analysis)
- [Rust Dump](Practices-Rust-Dump)
