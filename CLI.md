# The `quinjet` command line

`quinjet` is one binary with two faces. Run it with no verb and it opens the
terminal interface: the Changes tab, the commit history, the pull-request pane
with its live checks and foldable Actions logs. Run it with a verb and it does
exactly one of those things and exits, on stdout, with no terminal to hold.

The two are not two implementations. Repository and GitHub data operations use
`cli::Command`, and the interface's Git worker executes those commands through
the same session a verb does. Browser opening uses one shared helper.
Presentation state such as focus, scrolling, folding, filtering, and mouse
capture remains specific to the terminal interface.

```bash
quinjet                          open the terminal interface here
quinjet tui ~/code/project       open it somewhere else
quinjet status                   what the Changes tab shows
quinjet diff --staged            what its diff pane shows for the index
quinjet pr checks 12 --watch     what the pull-request pane polls for
quinjet pr logs 12 clippy        one check run's steps and its log
quinjet completions bash         generate metadata without a repository
quinjet completions --install    install completions and the q shortcut
quinjet man --dir ./man1         generate all manual pages on demand
quinjet capabilities --json      inspect the installed command surface
quinjet project list --json      recent projects and all linked worktrees
quinjet update --check           check the latest stable release
```

## Start here

| Page | What it covers |
| --- | --- |
| [Getting started](CLI-Getting-Started) | Installing, `-C`, the shape of a command, and the first five things worth running |
| [Conventions and contracts](CLI-Conventions) | The `--json` guarantee, stdout versus stderr, the exit-code table, what needs `git` and what needs `gh` |
| [The terminal interface](CLI-TUI) | The verb-less form, its flags, and which key on screen maps to which verb |

## Reading a repository

| Page | What it covers |
| --- | --- |
| [`quinjet status`, `diff`, `log`, `show`, `search`](CLI-Repository) | The working tree, the patch, the history, one commit, and list search |
| [`quinjet --remote`, `remote list`, `remote forget`](CLI-Remote) | Run on an SSH machine and inspect recent remote repositories |
| [`quinjet branch`](CLI-Branch) | Listing, switching, creating, renaming, deleting, and comparing without a checkout |
| [`quinjet stash`](CLI-Stash) | The whole stash workflow, including previewing one as a patch |
| [`quinjet worktree list`](CLI-Worktree) | Linked checkouts of the same repository |
| [`quinjet project list`](CLI-Project) | Recently opened repositories grouped with their linked worktrees |

Account switching: [`quinjet account list`, `account switch`](CLI-Account).

## Changing a repository

| Page | What it covers |
| --- | --- |
| [`quinjet stage`, `unstage`, `discard`, `remove`, `commit`, `resolve`, `cherry-pick`, `revert`](CLI-Changes) | Top-level verbs that move the index, working tree, or `HEAD` |
| [`quinjet fetch`, `pull`, `push`, `sync`, `repos`](CLI-Remotes) | Talking to remotes, and which GitHub repositories this checkout points at |

## Pull requests

| Page | What it covers |
| --- | --- |
| [`quinjet pr`](CLI-Pull-Request) | Metadata, commits, files, conversation, checks, reviews, lifecycle, merge, metadata editing, and notifications |
| [`quinjet stack`](CLI-Stack) | Ordered stacked pull requests and exact composed range comparisons |

## Graftcode

| Page | What it covers |
| --- | --- |
| [`quinjet mcp`](CLI-Mcp) | The MCP server agents start themselves, and connecting the agents on this machine |
| [`quinjet ai`](CLI-Ai) | Claude commit messages, reviews, failing-check explanations, and pull-request triage |
| [`quinjet graft`](CLI-Graft) | The shared gateway, serving one repository for typed Grafts, and calling other gateways with repository context |

## About Quinjet itself

| Page | What it covers |
| --- | --- |
| [`quinjet completions`, `man`](CLI-Generated) | Shell completion scripts and manual pages, generated from the command tree |
| [`quinjet capabilities`](CLI-Generated-Capabilities) | Machine-readable discovery of commands, arguments, values, and output modes |
| [`quinjet update`](CLI-Update) | Checking releases and replacing the running executable after checksum verification |

## Guides

| Page | What it covers |
| --- | --- |
| [Installation](Guides-Installation) | Every package manager, the container image, updates, and shell completions |
| [Using Quinjet](Guides-Usage) | Views, keyboard shortcuts, pull requests, the cache, and separate GitHub accounts |
| [Performance and safety](Guides-Performance-and-Safety) | The bounds and isolation rules that keep the interface responsive |
| [Installing from the Ubuntu PPA](Guides-Ppa) | Launchpad PPA setup on Ubuntu, upgrades, package contents, and removal |
| [Installing with apt](Guides-Apt) | Signed Debian and Ubuntu repository setup, upgrades, package contents, and removal |
| [Installing with Snap](Guides-Snap) | Snap Store installation, the `q` alias, updates, and removal |
| [Installing with Winget](Guides-Winget) | Windows installation, upgrades, package inspection, and removal |
| [Installing with Homebrew](Guides-Homebrew) | Tap installation on macOS and Linux, upgrades, package contents, and removal |
| [Watching CI from a script](Guides-Watching-CI) | Blocking on checks, reading the verdict from an exit code, and pulling a failing job's log out with `jq` |
| [Automating Quinjet](Guides-Automation) | Capability discovery, JSON contracts, non-interactive behavior, and completion setup |
| [Quinjet and Graftcode](Guides-Graftcode) | Connecting agents once, the shared gateway, Claude in Quinjet, and typed Grafts |

## The short version

```bash
quinjet status                        branch, index, working tree
quinjet diff --staged                 the patch a commit would record
quinjet log -n 10                     the ten most recent commits
quinjet branch list --all             local and remote-tracking branches
quinjet stash list                    what is stashed
quinjet pr view 12                    a pull request's metadata
quinjet pr view 12 --watch            refresh the metadata until stopped
quinjet pr conversation 12 --watch    follow the conversation until stopped
quinjet pr checks 12 --watch          block until CI settles, exit non-zero if it did not go green
quinjet pr logs 12 clippy --watch     tail a running job's log
quinjet update --check                check whether a newer stable release exists
```

Every read takes `--json` and prints one document on stdout, except while
watching, where it prints one compact document per read. Errors, hints and
warnings go to stderr. Exit codes are part of the contract, so a script can
drive Quinjet without a terminal. See
[conventions and contracts](CLI-Conventions) for the details.
