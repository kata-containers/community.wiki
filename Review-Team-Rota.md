# Kata Review Team Rota page

* [Kata Review Team Rota page](#kata-review-team-rota-page)
    * [Pull Requests (PRs)](#pull-requests-prs)
        * [Finding the open PRs](#finding-the-open-prs)
    * [Issues](#issues)
        * [Issue backlog](#issue-backlog)
        * [Finding new issues](#finding-new-issues)
    * [Check or add CI stability issues](#check-or-add-ci-stability-issues)
    * [The Rota](#the-rota)

This Kata Containers project runs a rolling rota of members and volunteers who donate some of their time to try and assess, review and generally push along and reduce any PR backlog across the repos.

For full details of what this team does and who can join, see [the Kata Rota Process documentation](https://github.com/kata-containers/community/blob/master/Rota-Process.md).

## Pull Requests (PRs)

### Finding the open PRs

- [PRs that are ready for review](https://github.com/pulls?page=1&q=is%3Aopen+is%3Apr+org%3Akata-containers+-label%3Ado-not-merge+-label%3Awip&utf8=%E2%9C%93)

  Note: If you look at the url for the link above, all the ugly parameters are there to exclude `do-not-merge` and `wip` (work in progress) PRs since they denote the PR is essentially "not ready yet".

The view is sortable. Some useful sort orders are:

- [Oldest PRs](https://github.com/pulls?q=is%3Aopen+is%3Apr+org%3Akata-containers+-label%3Ado-not-merge+-label%3Awip+sort%3Acreated-asc)
- [Least recently updated](https://github.com/pulls?q=is%3Aopen+is%3Apr+org%3Akata-containers+-label%3Ado-not-merge+-label%3Awip+sort%3Aupdated-asc)

  The "least loved" PRs which may have been forgotten or have just gone stale and out of date.

- [Highest priority PRs](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Aopen+is%3Apr+org%3Akata-containers+-label%3Ado-not-merge+-label%3Awip+label%3AP1)

- [Medium priority PRs](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Aopen+is%3Apr+org%3Akata-containers+-label%3Ado-not-merge+-label%3Awip+label%3AP2)

- [Important PRs](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Aopen+is%3Apr+org%3Akata-containers+-label%3Ado-not-merge+-label%3Awip+label%3AP2)

It can also be a good idea to review any high priority PRs that may be open. You can find those by searching on the labels [P1](https://github.com/search?q=org%3Akata-containers+is%3Apr+is%3Aopen+label%3AP1) and [P2](https://github.com/search?q=org%3Akata-containers+is%3Apr+is%3Aopen+label%3AP2) for instance.

## Issues

### Issue backlog

- https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Akata-containers+

- [Issue backlog for whole project](https://github.com/orgs/kata-containers/projects/23)

### Finding new issues

- [Issues that have not been reviewed](https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+org%3Akata-containers+label%3Aneeds-review)

## Check or add CI stability issues

If the CI jobs has some known issues should be added in:

http://jenkins.katacontainers.io/view/CI%20Status/


## The Rota

The Rota is divided into three main regions of the world, the aim being to try and spread the reviewers availability evenly across timezones. This is not a strict rule, but if you can, please try to pair yourself up with reviewers from different timezones than yourself.

<!--
 TIP: a single [username] is enough!
-->

| YYYY-MM-DD |      APAC           |              EMEA            |          AMER                  | Notes
| ---------- | --------------------| ---------------------------- | ------------------------------ |--------
| 2021-01-04 |                     | [fidencio]                   | [egernst] [chavafg]            | |
| 2021-01-11 |                     |                              | [jcvenegas] [tedyu]            | |
| 2021-01-18 |                     | [jodh-intel] [pmores]        | [raravena80] [devimc]          | |
| 2021-01-25 | [jongwu]            | [c3d] [snir911]              | [GabyCT]                       | |
| 2021-02-01 | [bergwolf]          |                              | [amshinde] [cmaf]              | |
| 2021-02-08 |                     | [fidencio]                   | [egernst] [chavafg]            | |
| 2021-02-15 |                     |                              | [jcvenegas] [tedyu]            | |
| 2021-02-22 |                     | [jodh-intel] [pmores]        | [raravena80] [devimc]          | |
| 2021-03-01 | [jongwu]            | [c3d] [snir911]              | [GabyCT]                       | |
| 2021-03-08 | [bergwolf]          |                              | [amshinde] [cmaf]              | |
| 2021-03-15 |                     | [fidencio]                   | [egernst] [chavafg]            | |
| 2021-03-22 |                     |                              | [jcvenegas] [tedyu]            | |
| 2021-03-29 |                     | [jodh-intel] [pmores]        | [raravena80] [devimc]          | |
| 2021-04-05 | [jongwu]            | [c3d] [snir911]              | [GabyCT]                       | |
| 2021-04-12 | [bergwolf]          |                              | [amshinde] [cmaf]              | |
| 2021-04-19 |                     | [fidencio]                   | [egernst] [chavafg]            | |
| 2021-04-26 |                     |                              | [jcvenegas] [tedyu]            | |
| 2021-05-03 |                     | [jodh-intel] [pmores]        | [raravena80] [devimc]          | |
| 2021-05-10 | [jongwu]            | [c3d] [snir911]              | [GabyCT]                       | |
| 2021-05-17 | [bergwolf]          |                              | [amshinde] [cmaf]              | |
| 2021-05-24 |                     | [fidencio]                   | [egernst] [chavafg]            | |
| 2021-05-31 |                     |                              | [jcvenegas] [tedyu]            | |
| 2021-06-07 |                     | [jodh-intel] [pmores]        | [raravena80] [devimc]          | |
| 2021-06-14 | [jongwu]            | [c3d] [snir911]              | [GabyCT]                       | |
| 2021-06-21 | [bergwolf]          |                              | [amshinde] [cmaf]              | |
| 2021-06-28 |                     | [fidencio]                   | [egernst] [chavafg]            | |
| 2021-07-05 |                     |                              | [jcvenegas] [tedyu]            | |
| 2021-07-12 |                     | [jodh-intel] [pmores]        | [raravena80] [devimc]          | |
| 2021-07-19 | [jongwu]            | [c3d] [snir911]              | [GabyCT]                       | |
| 2021-07-26 | [bergwolf]          |                              | [amshinde] [cmaf]              | |

[amshinde]: https://github.com/amshinde
[bergwolf]: https://github.com/bergwolf
[c3d]: https://github.com/c3d
[caoruidong]: https://github.com/caoruidong
[chavafg]: https://github.com/chavafg
[cmaf]: https://github.com/cmaf
[devimc]: https://github.com/devimc
[egernst]: https://github.com/egernst
[fidencio]: https://github.com/fidencio
[GabyCT]: https://github.com/GabyCT
[ganeshmaharaj]: https://github.com/ganeshmaharaj
[grahamwhaley]: https://github.com/grahamwhaley
[jcvenegas]: https://github.com/jcvenegas
[jodh-intel]: https://github.com/jodh-intel
[jongwu]: https://github.com/jongwu
[marcov]: https://github.com/marcov
[pmores]: https://github.com/pmores
[pennyzct]: https://github.com/Pennyzct
[raravena80]: https://github.com/raravena80
[sboeuf]: https://github.com/sboeuf
[snir911]: https://github.com/snir911
[tedyu]: https://github.com/tedyu
