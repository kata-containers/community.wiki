A list of possible work items for the [[NDSU 2023-Q1 outreach project|Outreach---Internship-programs#ndsu-capstone-class-january---may-2023]]:

## "one-liner" task ideas

| Who's interested? | subsystem | task | notes |
|-|-|-|-|
| Alec? | `kata-manager` | [Remove incorrect cgroupsv2 check](https://github.com/kata-containers/kata-containers/issues/6259) | |
| Gabe | `kata-manager` | [Handle missing `jq` command](https://github.com/kata-containers/kata-containers/issues/6270) |[done](https://github.com/kata-containers/kata-containers/pull/6309) |
| Jenny? | `kata-manager` | [Call `kata-runtime check` before trying to create a container](https://github.com/kata-containers/kata-containers/issues/6281) |
| Gabe | `kata-manager` | [Kata Manager should check for dependencies it needs itself even with -f](https://github.com/kata-containers/kata-containers/issues/6302) | [done](https://github.com/kata-containers/kata-containers/pull/6309)
| Chris | `runtime-rs` | [Fix comment typo](https://github.com/kata-containers/kata-containers/issues/6256) | |
| Max | `tests` repo | [Add binary to `.gitignore` file](https://github.com/kata-containers/tests/issues/4790) | |

### The good-first-issue list

- https://github.com/issues?q=is%3Aopen+is%3Aissue+org%3Akata-containers+label%3Agood-first-issue

## Main task ideas

| Who's interested? | subsystem | task | notes |
|-|-|-|-|
| Gabe | `kata-ctl` | [rewrite log parser in rust](https://github.com/kata-containers/kata-containers/issues/5350) | |
| | `kata-ctl` | [backwards compat](https://github.com/kata-containers/kata-containers/issues/6090) | Make tool work with existing golang runtime |
| | `kata-ctl` / `libs` | [Move CPU functions and write a few more](https://github.com/kata-containers/kata-containers/issues/6383) | |
| | `kata-ctl` | [iptables command](https://github.com/kata-containers/kata-containers/issues/5343) | reading/writing a file and using agent API. |
| | `kata-ctl` | [merge in agent-ctl](https://github.com/kata-containers/kata-containers/issues/5348) | Partly mechanical work, but could include refactoring and switch to traits (see below). |
| | `kata-ctl` | [switch to slog](https://github.com/kata-containers/kata-containers/issues/5401) | [draft PR exists](https://github.com/kata-containers/kata-containers/pull/5878). I'll work with whoever is interested to explain this. |
| | `agent-ctl` | [rewrite to using rust traits](https://github.com/kata-containers/kata-containers/issues/6222) | |
| | `agent-ctl` | [Implement UpdateInterface](https://github.com/kata-containers/kata-containers/issues/6224) | |
| | `agent-ctl` | [Implement UpdateRoutes](https://github.com/kata-containers/kata-containers/issues/6225) | |
| | `agent-ctl` | [Implement AddARPNeighbors](https://github.com/kata-containers/kata-containers/issues/6226) | |
| | `agent-ctl` | [Implement UpdateContainer](https://github.com/kata-containers/kata-containers/issues/6227) | |
| | `agent-ctl` | [Implement AddSwap](https://github.com/kata-containers/kata-containers/issues/6228) | |
| | `agent-ctl` | [Support setting hostname](https://github.com/kata-containers/kata-containers/issues/6229) | |
| | `agent-ctl` | [Support setting rlimits](https://github.com/kata-containers/kata-containers/issues/6230) | |
| | `runtime-rs` | Help support CH device types | type conversions, RPC, tests |
| | `runtime-rs` | [Implement Persist trait for Cloud Hypervisor](https://github.com/kata-containers/kata-containers/issues/6202) | |
| | `tooling` | [rewrite markdown checker in rust](https://github.com/kata-containers/tests/issues/5405) | dev/test tool. Recursive file reading and parsing. |
| | `tooling` | [Write versions database checker in rust](https://github.com/kata-containers/kata-containers/issues/3918) | Involves YAML parsing and network checks |

## Task board

- https://github.com/orgs/kata-containers/projects/36/views/1

## Thoughts

- Multiple students could work on each task?
- James to explain agent API and `agent-ctl` tool.
- James to [explain assisted PR process](https://github.com/kata-containers/community/wiki/Assisted-PR-process).
- James to explain OCI `config.json` file.