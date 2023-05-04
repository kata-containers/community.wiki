## Overview

This page lists some initial tasks that Kata Containers outreach students should consider performing early on in the process.

## Advice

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

## Assumptions and requirements

For details of required skills and knowledge, required hardware, _etc_,
see the [[pre-flight checklist page|Outreach-preflight-checklist]].

## Required skills and knowledge

### Tasks

The table below shows a list of preparatory tasks you should consider
attempting.

> **Note:** Not all these tasks are required and they certainly don't all need to
> be completed simultaneously!

| When? | Category | Type | Task | Notes |
|-|-|-|-|-|
| :warning: day 1 | environment | required | Install rust toolchain | https://www.rust-lang.org/tools/install or distro-packaged version |
| :warning: day 1! `(*)` | code | **very strongly recommended** | Start reading and writing rust _from day 1_ | Start reading ["the rust book"](https://doc.rust-lang.org/book) and write that `"hello, world!"` program asap! |
| week 1 | project | required | Read and agree to our [code of conduct](https://github.com/kata-containers/community/blob/main/CODE_OF_CONDUCT.md) | |
| week 1 | environment | required | Setup a Linux development environment (Ubuntu, Fedora, _etc_) | You can use a [GitHub codespace environment](https://github.com/features/codespaces) for basic compilation, and you may be able to run a Kata Container in that environment. |
| week 1 | read | strongly recommended | Read the [project overview and onboarding presentation](https://katacontainers.io/learn) |
| week 1 | environment | strongly recommended | Ensure you have a backup strategy for your development environment | This could be as simple as `git push` |
| week 1 ideally | install | required | Learn how to [install Kata](https://github.com/kata-containers/kata-containers/blob/main/docs/install/README.md) | Create a Kata container using containerd |
| week 1 ideally| project | recommended | Found a problem? | Please [raise a GitHub issue!](https://github.com/kata-containers/kata-containers/issues/new/choose) :smile: |
| week 1 | setup | recommended | [Join the Kata community](https://github.com/kata-containers/community/tree/main#join-us) | Join all channels if possible |
| before raising a PR | docs | recommended | Read the Kata [contributing guide](https://github.com/kata-containers/community/blob/main/CONTRIBUTING.md) | Skim and refer back as necessary |
| first 2 weeks ideally | contribute | :warning: **very strongly recommended** :warning: | **Raise a "one liner" PR** (of any type) | Even a one letter typo PR is good. This will help you ensure git is configured correctly, and give you contact with the community via the PR reviewers. Plus it will help you understand our CI systems and the checks performed on all PRs, which will save you a lot of time later. |
| within first 6 weeks | contribute | :warning: **very strongly recommended** :warning: | Raise a tiny/small _rust_ PR | Again, it doesn't matter that it's small: we're starting to build up the complexity incrementally |
| any time | familiarise | recommended | Try out a few tasks in the [[Things-for-a-developer-to-do-after-installing-Kata]] |
| any time | familiarise | recommended | ["Lurk" in the Kata Architecture Committee meeting](https://github.com/kata-containers/community/tree/main#architecture-committee-meetings) | Just listen in, or participate |
| any time | familiarise | recommended | Look at our [project glossary](https://github.com/kata-containers/kata-containers/wiki/Glossary) | Feel free to update as necessary |
| any time | familiarise | recommended | Look over our [main repository](https://github.com/kata-containers/kata-containers) | |
| any time | familiarise | optional | Look over our [tests repository](https://github.com/kata-containers/tests) | May be of interest, but most outreach test work will be unit testing (in the main repository) |
| any time | familiarise | recommended | Read the Kata design docs ([current gen](https://github.com/kata-containers/kata-containers/tree/main/docs/design/architecture) and [next gen](https://github.com/kata-containers/kata-containers/tree/main/docs/design/architecture_3.0)) |
| any time | project | desirable | Please add to [the suggestions page](Outreach-process-improvement-ideas) | This could help you all now and will benefit future outreach projects! |

Key:

- `(*)`: Day 1? Seriously? Yes! :smile:

### Tasks advice

> **Note:**
>
> Yes, some of this is repeated in the table above, but
> these points are so important that they cannot be stressed enough ;)

- Keep asking questions.
- Ask for help when you need it!
- Start reading and writing rust code as early as possible.

## Questions and answers

### What tasks should I work on?

Your mentors will work with you to identify tasks that are
interesting, challenging and educational.

To help the mentors identify suitable tasks, they will need to know a
little about you, specifically:

- What computer languages you already know.
- What computer language(s) you want to learn.
- How long you have been programming. 
- What areas interest you.
- _etc_.

### I am not happy with the task I've been given to work out. What should I do?

Speak to your mentors! They will help you to either find a different
way of approaching the task, or identify a more suitable task for you.

### Should I wait for a few weeks before asking questions?

**No!** Please ask questions as soon as you have them so your mentors
can help you quickly.

### When should I start working on my task?

As soon as possible. It's important to start trying to attack the
problem as early as possible.

Also, aim to work consistently: allocate the required number of hours
per week for the Kata Containers outreach work and stick to it.

Do **not** adopt one of the following approaches:

- > "I'll do the bare minimum for a few weeks, until I've learned rust."

- > "I'll wait until the last week or so before starting to code."

- > "I'll let my team do most of the work."

Why?

- Your mentors will notice and grade you accordingly!

- You will not be taking advantage of the unique opportunity you have been given.

  Lots of folk want to get involved in Kata Containers but don't get
  the "one on one" mentoring opportunity you have, so don't waste it! ;)

- You will be letting yourself down.

  The contributions you make will exist in the git history of the
  project forever. They can also act as part of your résumé / CV,
  so make them good.

### I am struggling to learn rust / I give up with rust! / rust is too hard

We've all been there :smile: Rust is an exceptionally difficult
language to learn, but it's worth it!

The best advice we can give is:

- Keep learning about it.

  Read the official docs, read articles about rust, _etc_.

- Keep talking to each other and your mentors about it.

- Read as much rust code as possible.

- Start trying to write simple rust programs as early as possible.

  Try to get in the habit of writing simple "self contained" [*] test
  programs. These are good to cement knowledge of particular language
  features, interesting rust crates, or to explore areas you are
  struggling with.

  [*] - a `main.rs` file. If you want to get elaborate, you could make
  the program accept some command-line arguments to control the
  behaviour of your test program.

- Ask your mentors for help.

  - They have tips and tricks.
  - They may also be able to provide you with sample programs to help you grasp difficult concepts.
  - They will find code/doc examples to help you understand areas you
    are struggling with.

Ultimately, learning rust is no different to learning any other language. Eventually, your
brain _will_ absorb it, but it does tend to take longer with rust!

### When should I start writing code?

Day 1, if not before! You cannot learn programming purely from books, presentations
or videos. You need to do it ;)

Have a go. Try to write a simple program. Make mistakes. If you get stuck, ask for help.

### Do I need to learn every feature in rust before I start writing PRs?

Absolutely not! You **do not** need to be a rust language expert to
make major contributions to the Kata project.

Don't get caught in the trap of thinking you need to know everything.
Just start writing a few test programs a

### Can I work in a group or small team?

Whether you each work on a small project individually, or form small
groups is up to you and your educational establishment. There are
benefits and complications with both approaches, some of which are
listed below.

#### Advantages of working in a small group

- Can be a great way to learn more quickly.

  Think "pair programming".

- The challenge is shared.

- Guarantees that you will communicate with one another!

- Keeps you motivated.

#### Disadvantages of working in a small group

- Complicates development.

  See the [sharing a git repo](Outreach-student-sharing-a-git-repo) page.

- Can be awkward if one of you is ill, or on holiday, or doing most
  of the work.

- You may need to compromise on your preferred approach and on which
  parts of the task you work on.

### What are the advantages and disadvantages of working alone?

#### Advantages of working individually on a task

- You have full control:
  - You get to make all the decisions.
  - You get to write all the code.
  - You get all the credit for the task ;)

#### Disadvantages of working individually on a task

- You may not communicate enough with your team.

  Even if the rest of the outreach team are working on other issues,
  you should all communicate regularly, ideally daily.

- You may get "stuck".

  If you don't know what to do next, or you cannot resolve an issue,
  **speak to your mentors** who will help you overcome this! :smile:

### What if I decide later that I'd like to work in a team?

That can usually be accommodated, but it's easier if you make this
decision earlier rather than later in the project cycle.

### When should I raise a PR?

> TL;DR: As early as possible! :smile:

_Should I wait for my code to be perfect before raising a PR?_ **No!**

It's **never** too early to raise a PR. It doesn't even matter if the code doesn't compile!

Simply add the
[`wip` or `rfc` labels](https://github.com/kata-containers/community/blob/main/CONTRIBUTING.md#github-labels-and-keywords-that-block-prs)
to let the community know this is early code and we can start to help
you. The sooner you show the community what you're working on, the
sooner we can all help you fix problems, discuss the design, make
suggestions, give battle-hardened advice, provide pointers to existing
library code you could use, _etc_.

Remember: Nobody is an expert in everything and everybody involved in the
project wants to see it succeed, so you **will** benefit from
raising that early PR.

### I feel uncomfortable raising a PR as I'm only just starting to learn rust

It's difficult, but try not to fall into this trap! Remember that
**everyone** has been through this process themselves. And all those
community members know how hard rust is to learn and will be keen to
help you avoid some of the pitfalls they faced! You'll also get extra
kudos for raising a PR! :smile:

It may feel awkward, but you'll end up learning rust a *lot* faster if
you can raise those PRs as early as possible.

If you _really_ don't want to raise a PR (and seriously, you should ;), there is another option:

#### Create a private branch

- Push your `git` branch to your fork of the Kata code on GitHub.
- Go to `https://github.com/${your-github-user}/kata-containers/settings`
- Click "Collaborators".
- Click the green "Add people" button
- Add your fellow team members and/or mentors.
- The collaborators can then see your branch and make comments and
  suggestions.

### What if I break Kata by raising a PR containing bugs?

You can't do that, even by mistake! :smile:

We run multiple
[CI systems](https://github.com/kata-containers/community/wiki/Controlling-the-CI),
multiple static analysis systems and require _at least_ two senior
project members to "sign off" / approve / "ack" your code before it
can "land" (be merged into the `main` branch). So even if your PR does
somehow get through all these checks and breaks Kata, that _would
**not** be your fault_: it would be the fault of those who approved
the code.

### My PR is becoming a lot bigger than I thought. What should I do?

Talk to your mentor(s) and they will likely suggest that you break the
code into smaller parts which can be converted into individual smaller
PRs. They will help you do this.

### What if I raise my "main" rust PR at the end of the outreach project?

Spending months working on a large piece of code "in private" and
then raising a PR right at the end of the project isn't a good
strategy in general. Since the mentors and the community cannot see
the progress you're making, you may find that you need to rework the
code significantly, or possibly even rewrite it entirely (although
that's unlikely).

There is also the risk that since you've kept what you're working on
hidden, that others in the community might be working on the same
feature / bug fix. We try to minimise this by ensuring that you have
an assigned issue that describes the work before you start writing the
code, but there have been a few incidents (at least three) in the past
where multiple folk have raise PRs for the same work.

Hence, it is strongly suggested that you raise a PR as early as
possible.

### What if my PR hasn't been merged by the end of the outreach project?

Your mentors will provide feedback to your professor or teacher as
close to the end of the outreach project as possible, to give you as
much time as possible to complete the task.

However, if your PR hasn't been merged, this is not necessarily a
reflection on you. The CI often complicates (slows down) PRs merging.

As a minimum, by the end of the outreach project you should aim to:

- Have raised at least _two_ PRs:
  - The first is your "typo" fix.
  - The second is your "main" work item.
- Your typo PR should have been merged.
- The code on your main PR should compile, and include documentation
  if appropriate.
- If you add unit tests, you'll get extra credit as these are
  critically important to maintain quality.

### Can I continue to work on my PR after the outreach project ends?

Of course! Although you will be graded at the end of the outreach
project, you are still allowed to finish any outstanding work after
the project officially ends.

### Can I continue to work on Kata after the outreach project ends?

Again, of course! Feel free to contribute as and when you wish. All
contributions are valuable to the project.

## Final thoughts

How are you feeling?

- Good: Great! :smile:
- Not so good:
  - goto [Advice](#advice).
  - If that doesn't help, goto [The Golden Rule](#the-golden-rule).

## Appendices

### Terminology

| Term | Description | Notes |
|-|-|-|
| CI | [Continuous Integration (system)](https://github.com/kata-containers/community/wiki/Controlling-the-CI) | auto-triggered test system |
| PR | [Pull Request](https://docs.github.com/en/pull-requests) | A set of changes (patches) to review |

### Linux development and test environment

See the [[pre-flight checklist page|Outreach-preflight-checklist]].

## See also

- [[Outreach-preflight-checklist]] 
- [[Outreach-mentor-checklist]] 
- [[Outreach-process-improvement-ideas]]
- [[Outreach-student-sharing-a-git-repo]]
