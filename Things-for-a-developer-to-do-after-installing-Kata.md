# Things for a developer to do after installing Kata Containers

## Assumptions

- You're a developer ;)

## Introduction

You've [installed Kata
Containers](https://github.com/kata-containers/kata-containers/tree/main/docs/install)
and tried running some workloads. What do you do now? Here are some
suggestions to get you more familiar with the project so you can start
thinking about [contributing to Kata Containers](https://github.com/kata-containers/community/blob/main/CONTRIBUTING.md).

## Ideas

> **Notes:**
>
> - These ideas focus mostly on the new rust ([`runtime-rs`](https://github.com/kata-containers/kata-containers/tree/main/src/runtime-rs)) runtime.
>
>   However, it helps to read the golang architecture docs as they are mostly still relevant and provide a holistic overview of a (any) Kata system.
>
> - For tasks that involve changing config files: the recommendation
>   is to **not** touch the default config files. Instead, create the
>   directory `/etc/kata-containers/` and copy the pristine config
>   files into this directory. Kata will read the files in this
>   directory first. So, you can hack around with this version of the
>  files and if you break things, simply delete the config files in
>   `/etc/kata-containers/`. This is equivalent to performing a
>   "factory reset" as Kata will then use the pristine (and working)
>   config files.

| Idea | Rationale | Notes |
|-|-|-|
| Read the [golang runtime architecture docs](https://github.com/kata-containers/kata-containers/tree/main/docs/design/architecture) | Understand golang system | |
| Read the [rust runtime architecture docs](https://github.com/kata-containers/kata-containers/tree/main/docs/design/architecture_3.0) | Understand rust system | |
| Read the [developer guide](https://github.com/kata-containers/kata-containers/blob/main/docs/Developer-Guide.md) | |
| Raise issues / PRs for prooblems found with the developer guide | Helpful to community | That doc probably needs a "refresh" given the amount of recent change in Kata! ;) |
| [Enable full debug](https://github.com/kata-containers/kata-containers/blob/main/docs/Developer-Guide.md#enable-full-debug) for Kata **and** containerd, and collect some debug logs | Help understand what Kata is doing | See if you can find the log entry to launch the configured hypervisor |
| Play with the `kata-runtime` utility command | Useful familiarisation | Try out `check`, `env` and [`exec`](https://github.com/kata-containers/kata-containers/blob/main/docs/Developer-Guide.md) to login the the **VM** itself |
| Change the default _hypervisor_ from QEMU to, say, Cloud Hypervisor | Useful familiarisation | Involves switching the [config file](https://github.com/kata-containers/kata-containers/#configuration) |
| Change the default _runtime_ from the default golang one to the rust one | Useful familiarisation | Careful! Both runtimes have the same name - [it's required](https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/README.md#shim-v2-architecture). Prove to yourself you are using the right one |
| Change the default _image_ from "image" to an "initrd" (initramfs) | Useful familiarisation | Only requires a change to the `[hypervisor.*]` section of the config file |
| Look at the configuration options for your chosen hypervisor and try changing some | Familiarisation | |
| Raise a simple "one liner" PR | Help understand how CIs and review process works | Look at the [good first issues](https://github.com/kata-containers/kata-containers/labels/good-first-issue) list |
| Build the [rust runtime](https://github.com/kata-containers/kata-containers/tree/main/src/runtime-rs) | Required to allow you to make changes and test them | |
| Build the [agent-ctl](https://github.com/kata-containers/kata-containers/tree/main/src/tools/agent-ctl) and interact with the [agent](https://github.com/kata-containers/kata-containers/tree/main/src/agent) | Useful to understand the role of and features provided by the agent | Try to break the agent by sending bad data / large messages! |
| Build the [katal-ctl](https://github.com/kata-containers/kata-containers/tree/main/src/tools/kata-ctl) and try out some of the commands | | Note you'll need to be using the rust runtime for any commands that talk to the agent! |
