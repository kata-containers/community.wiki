## Overview

This page lists some initial tasks that Kata Containers outreach students should consider performing early on in the process.

### Advice

Before we continue, let's pause for a classic quote from the cover of the Hitchhiker's Guide to the Galaxy...

```
🔴🔴🔴🔴⚪⚪  ⚪🔴🔴🔴🔴🔴⚪  🔴⚪⚪⚪⚪⚪🔴  ⚪🔴🔴🔴  🔴🔴🔴🔴🔴🔴🔴
🔴⚪⚪⚪🔴⚪  🔴⚪⚪⚪⚪⚪🔴  🔴🔴⚪⚪⚪⚪🔴  ⚪🔴🔴🔴  ⚪⚪⚪🔴⚪⚪⚪
🔴⚪⚪⚪⚪🔴  🔴⚪⚪⚪⚪⚪🔴  🔴⚪🔴⚪⚪⚪🔴  ⚪⚪⚪🔴  ⚪⚪⚪🔴⚪⚪⚪
🔴⚪⚪⚪⚪🔴  🔴⚪⚪⚪⚪⚪🔴  🔴⚪⚪🔴⚪⚪🔴  ⚪⚪🔴⚪  ⚪⚪⚪🔴⚪⚪⚪
🔴⚪⚪⚪⚪🔴  🔴⚪⚪⚪⚪⚪🔴  🔴⚪⚪⚪🔴⚪🔴  ⚪⚪⚪⚪  ⚪⚪⚪🔴⚪⚪⚪
🔴⚪⚪⚪🔴⚪  🔴⚪⚪⚪⚪⚪🔴  🔴⚪⚪⚪⚪🔴🔴  ⚪⚪⚪⚪  ⚪⚪⚪🔴⚪⚪⚪
🔴🔴🔴🔴⚪⚪  ⚪🔴🔴🔴🔴🔴⚪  🔴⚪⚪⚪⚪⚪🔴  ⚪⚪⚪⚪  ⚪⚪⚪🔴⚪⚪⚪

🔴🔴🔴🔴🔴🔴  ⚪⚪⚪🔴⚪⚪⚪  🔴⚪⚪⚪⚪⚪🔴  🔴🔴🔴  ⚪🔴🔴🔴🔴⚪
🔴⚪⚪⚪⚪🔴  ⚪⚪🔴⚪🔴⚪⚪  🔴🔴⚪⚪⚪⚪🔴  ⚪🔴⚪  🔴⚪⚪⚪⚪🔴
🔴⚪⚪⚪⚪🔴  ⚪🔴⚪⚪⚪🔴⚪  🔴⚪🔴⚪⚪⚪🔴  ⚪🔴⚪  🔴⚪⚪⚪⚪⚪
🔴🔴🔴🔴🔴🔴  🔴⚪⚪⚪⚪⚪🔴  🔴⚪⚪🔴⚪⚪🔴  ⚪🔴⚪  🔴⚪⚪⚪⚪⚪
🔴⚪⚪⚪⚪⚪  🔴🔴🔴🔴🔴🔴🔴  🔴⚪⚪⚪🔴⚪🔴  ⚪🔴⚪  🔴⚪⚪⚪⚪⚪
🔴⚪⚪⚪⚪⚪  🔴⚪⚪⚪⚪⚪🔴  🔴⚪⚪⚪⚪🔴🔴  ⚪🔴⚪  🔴⚪⚪⚪⚪🔴
🔴⚪⚪⚪⚪⚪  🔴⚪⚪⚪⚪⚪🔴  🔴⚪⚪⚪⚪⚪🔴  🔴🔴🔴  ⚪🔴🔴🔴🔴⚪
```

Please continue to refer to this advice whilst reading through the remainder of this document :smile:

Ok? Let's do this!

### The Golden Rule

By participating in a Kata Containers Outreach project you agree to be bound by the "Golden Rule":

> **Golden Rule:** If in doubt, ask a mentor!

Or in more detail...

> **Golden Rule:** If you...
>
> - get stuck
> - have questions
> - are worried about something
> - are confused
> - don't understand
> - just want to chat ;)
>
> ... ask one of your mentors!

### Required hardware

- You will need access to a Linux system for development and testing.

- Ideally, each student will have their own system, but sharing may be
  possible with care.

- If your personal system is not running Linux, although it is
  _possible_ to run Kata Containers on Linux using virtualisation
  technologies, this will require additional setup and incur a
  performance overhead.

> **Note:**
>
> See section [Linux development and test environment](#-linux-development-and-test-environment)
> for further details.

### Required skills and knowledge

The table below shows some of the skills that you need for a
successful outreach project.

| Category | Type | Task | Notes |
|-|-|-|-|
| project | required | A GitHub account | |
| project | required | Familiarity with GitHub | Forking a repo, issues, labels, PRs, projects, _etc_ |
| tooling | essential | Familiarity a professional text editor, ideally with [LSP support](https://microsoft.github.io/language-server-protocol) | Common examples are `vim`, `emacs`, and Visual Studio. |
| tooling | essential | Familiarity with the [`git` version control system](https://git-scm.com) |
| environment | essential | Familiarity with the Linux command line | General concepts and the `bash` shell |
| skills | essential | Experience in at least one programming language | C/C++, Java, Python, _etc_ |
| hardware | essential | Permanent access to a Linux environment for development and testing | VPS systems should have support for virtualisation (Linux kernel KVM support), and have sufficient RAM memory for all students to run Kata simultaneously ;) |
| learn | helpful | Familiarity with [the markdown document format](https://en.wikipedia.org/wiki/Markdown) | All Kata docs are written in the [GitHub flavoured markdown variant](https://github.github.com/gfm) |
| tooling | recommended | Understand the implications of copying text files between Linux and Windows / Mac system (hint: line endings) | Only applies if you are not using a Linux environment for development |
| project | recommended | Familiarity with "containers" and differences to VMs (virtual machines) | Have you used docker, containerd? QEMU, VirtualBox, VMware, Parallels, _etc_? |

> **Note:**
>
> If you don't have some of these skills, your mentors can help you,
> but you may need to reconsider if all these skills are new to you.

### Tasks

The table below shows a list of preparatory tasks you should consider
attempting.

Not all these tasks are required and they certainly don't all need to
be completed simultaneously!

| When? | Category | Type | Task | Notes |
|-|-|-|-|-|
| :warning: day 1 | environment | required | Install rust toolchain | https://www.rust-lang.org/tools/install or distro-packaged version |
| :warning: day 1! `(*)` | code | **very strongly recommended** | Start reading and writing rust _from day 1_ | Start reading ["the rust book"](https://doc.rust-lang.org/book) and write that `"hello, world!"` program asap! |
| week 1 | project | required | Agree to our [code of conduct](https://github.com/kata-containers/community/blob/main/CODE_OF_CONDUCT.md) | |
| week 1 | environment | required | Setup a Linux development environment (Ubuntu, Fedora, _etc_) | You can use a [GitHub codespace environment](https://github.com/features/codespaces) for basic compilation, and you may be able to run a Kata Container in that environment. |
| week 1 | read | strongly recommended | Read the [project overview and onboarding presentation](https://katacontainers.io/learn) |
| week 1 | environment | strongly recommended | Ensure you have a backup strategy for your development environment | This could be as simple as `git push` |
| week 1 ideally | install | required | Learn how to [install Kata](https://github.com/kata-containers/kata-containers/blob/main/docs/install/README.md) | Create a Kata container using containerd |
| week 1 ideally| project | recommended | Found a problem? | Please [raise a GitHub issue!](https://github.com/kata-containers/kata-containers/issues/new/choose) :smile: |
| week 1 | setup | recommended | [Join the Kata community](https://github.com/kata-containers/community/tree/main#join-us) | Join all channels if possible |
| before raising a PR | docs | recommended | Read the Kata [contributing guide](https://github.com/kata-containers/community/blob/main/CONTRIBUTING.md) | Skim and refer back as necessary |
| first 2 weeks ideally | contribute | :warning: **very strongly recommended** :warning: | **Raise a "one liner" PR** | Even a one letter typo PR is good. This will help you ensure git is configured correctly, and give you contact with the community via the PR reviewers. Plus it will help you understand our CI systems and the checks performed on all PRs, which will save you a lot of time later. |
| any time | familiarise | recommended | ["Lurk" in the Kata Architecture Committee meeting](https://github.com/kata-containers/community/tree/main#architecture-committee-meetings) | Just listen in, or participate |
| any time | familiarise | recommended | Look at our [project glossary](https://github.com/kata-containers/kata-containers/wiki/Glossary) | Feel free to update as necessary |
| any time | familiarise | recommended | Look over our [main repository](https://github.com/kata-containers/kata-containers) | |
| any time | familiarise | optional | Look over our [tests repository](https://github.com/kata-containers/tests) | May be of interest, but most outreach test work will be unit testing (in the main repository) |
| any time | familiarise | recommended | Read the Kata design docs ([current gen](https://github.com/kata-containers/kata-containers/tree/main/docs/design/architecture) and [next gen](https://github.com/kata-containers/kata-containers/tree/main/docs/design/architecture_3.0)) |
| any time | project | desirable | Please add to [the suggestions page](Outreach-process-improvement-ideas) | This could help you all now and will benefit future outreach projects! |

Key:

- `(*)`: Day 1? Seriously? Yes! :smile:

## Final thoughts

How are you feeling?

- Good: Great! :smile:
- Not so good:
  - goto [Advice](#advice).
  - If that doesn't help, goto [The Golden Rule](#the-golden-rule).

## Appendices

### Linux development and test environment

You will all need permanent access (for the duration of the project)
to a Linux system with the rust toolchain installed. The system
**must** have virtualisation enabled to allow you to create Virtual
Machines (VMs). If the environment itself is virtualised, _nested
virtualisation_ must also be enabled.

#### System specification

> **Note:**
>
> - The figures in the table below are approximate **minimum** values,
>   except for GitHub Codespace which shows actual values, correct at the
>   time of writing.
> - The figures combine minimum values for rust development and
>   the running of a Kata Container.
> - The Kata Containers [configuration file](https://github.com/kata-containers/kata-containers#configuration)
>   does allow you to adjust some of the resources used to run a Kata Container.

| System | Usable for development? | Can run Kata? | Performance | Virtualisation | memory (RAM) | Disk space | CPU | Notes |
|-|-|-|-|-|-|-|-|-|
| "Bare metal" Linux server (a physical computer) | yes | yes | best | [^1] | 4G / user | 3G / user | 1 / user |
| Personal Linux system | yes | yes | good | [^1] | 4G | 3G | 1 |
| Personal non-Linux system | yes | **maybe** | ok | [^1]. Nested virtualisation performance overhead | 4G | 3G | 1 | Need to install Linux in a VM first |
| Linux VPS (cloud system) | yes | **maybe** | varies | **May disallow VMs!** [^2] | 4G / user | 3G / user | 1 / user | Depends on system spec & available CPU features |
| GitHub Codespace (a VPS) | yes | no [^3] | ok | [^3] | 4G | 16G | 2 | Figures are actual values |

Key:

[^1]: You may need to enable virtualisation in the BIOS / setup menu.

[^2]: A VPS needs to allow virtualisation (and possibly nested
virtualisation) to be usable. Not all cloud providers offer
virtualisation support.

[^3]: Although the GitHub Codespace environment supports
virtualisation, it appears that environment is a restricted
Docker-based one that does not provide systemd. Although it may be
possible to install and run Kata
Containers in this environment, it will be significantly more
difficult than other installation methods.

#### Setup steps

- [Install Kata Containers](https://github.com/kata-containers/kata-containers/tree/main/docs/install)

- [Check if the system is capable of running Kata Containers](https://github.com/kata-containers/kata-containers#hardware-requirements)

  > **Notes:**
  >
  > - Ironically, you need to install Kata to determine if your system is capable of running Kata! :smile:
  > - You may need to enable virtualisation in the BIOS / setup menu as it is sometimes disabled by default.

- [Install rust](https://www.rust-lang.org/tools/install)

- Install standard development tools

  - For Debian/Ubuntu systems, run:

    ```bash
    $ sudo apt -y install build-essential
    ```

  - For Fedora/Redhat type systems, run:

    ```bash
    $ sudo dnf -y install @development-tools
    ```

#### Other considerations

If the team are all using a single system, you will need to increase
the specification of the system (CPU, disk, memory). The table below
summarises why:

| Task | Main resource used | Notes |
|-|-|-|
| Run a Kata Container | memory | |
| Rust compiler | CPU, memory, disk | |
| Editor with LSP support | CPU, memory, disk | | LSP runs a separate rust build "in the background" |

