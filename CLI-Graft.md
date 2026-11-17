# Graftcode gateways

`quinjet graft` runs Quinjet on [Graftcode](https://graftcode.com) gateways and
calls other gateways' tools with repository context filled in. Most people
never type it: agents start [`quinjet mcp`](CLI-Mcp), which starts the
shared gateway on its own. The [Graftcode guide](Guides-Graftcode)
walks through the whole picture.

```bash
quinjet graft status
quinjet graft serve --publish
quinjet graft add review http://localhost:7400
quinjet graft call review summarize --pr 42
```

| Page | What it covers |
| --- | --- |
| [`quinjet graft start`, `status`, `stop`, `install`](CLI-Graft-Start) | The shared gateway behind `quinjet mcp` and the terminal interface |
| [`quinjet graft serve`](CLI-Graft-Serve) | A foreground gateway for one repository, for typed Grafts and other hosts |
| [`quinjet graft module`](CLI-Graft-Module) | Write the receiver module without starting a gateway |
| [`quinjet graft add`](CLI-Graft-Add) | Register another gateway under a short name |
| [`quinjet graft list`](CLI-Graft-List) | List registered gateways |
| [`quinjet graft remove`](CLI-Graft-Remove) | Forget a registered gateway |
| [`quinjet graft tools`](CLI-Graft-Tools) | List the tools registered gateways expose |
| [`quinjet graft call`](CLI-Graft-Call) | Call a tool with repository context |

Registered gateways live in `grafts.json` under the Quinjet state directory
(`QUINJET_STATE_DIR` overrides it). Gateway calls run through the same command
layer as every other verb, and the terminal interface runs them from the
command palette on a dedicated worker lane.
