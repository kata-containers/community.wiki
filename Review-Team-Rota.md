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
| 2020-08-03 | [bergwolf]          |                              | [amshinde]                     | |
| 2020-08-10 |                     | [fidencio]                   | [egernst] [chavafg]            | |
| 2020-08-17 |                     |                              | [jcvenegas] [tedyu]            | |
| 2020-08-24 |                     | [jodh-intel] [c3d]           | [raravena80] [devimc] [cmaf]   | |
| 2020-08-31 | [jongwu]            |                              | [GabyCT]                       | |
| 2020-09-07 | [bergwolf]          |                              | [amshinde]                     | |
| 2020-09-14 |                     | [fidencio]                   | [egernst] [chavafg]            | |
| 2020-09-21 |                     |                              | [jcvenegas] [tedyu]            | |
| 2020-09-28 |                     | [jodh-intel] [c3d]           | [raravena80] [devimc] [cmaf]   | |
| 2020-10-05 | [jongwu]            |                              | [GabyCT]                       | |
| 2020-10-12 | [bergwolf]          |                              | [amshinde]                     | |
| 2020-10-19 |                     | [fidencio]                   | [egernst] [chavafg]            | |
| 2020-10-26 |                     |                              | [jcvenegas] [tedyu]            | |
| 2020-11-02 |                     | [jodh-intel] [c3d]           | [raravena80] [devimc] [cmaf]   | |
| 2020-11-09 | [jongwu]            |                              | [GabyCT]                       | |
| 2020-11-16 | [bergwolf]          |                              | [amshinde]                     | |
| 2020-11-23 |                     | [fidencio]                   | [egernst] [chavafg]            | |
| 2020-11-30 |                     |                              | [jcvenegas] [tedyu]            | |
| 2020-12-07 |                     | [jodh-intel] [c3d]           | [raravena80] [devimc] [cmaf]   | |
| 2020-12-14 | [jongwu]            |                              | [GabyCT]                       | |
| 2020-12-21 | [bergwolf]          |                              | [amshinde]                     | |
| 2020-12-28 | ?                   | ?                            | ?                              | |


[amshinde]: https://github.com/amshinde
[bergwolf]: https://github.com/bergwolf
[caoruidong]: https://github.com/caoruidong
[chavafg]: https://github.com/chavafg
[c3d]: https://github.com/c3d
[devimc]: https://github.com/devimc
[egernst]: https://github.com/egernst
[GabyCT]: https://github.com/GabyCT
[ganeshmaharaj]: https://github.com/ganeshmaharaj
[grahamwhaley]: https://github.com/grahamwhaley
[jcvenegas]: https://github.com/jcvenegas
[jongwu]: https://github.com/jongwu
[jodh-intel]: https://github.com/jodh-intel
[marcov]: https://github.com/marcov
[pennyzct]: https://github.com/Pennyzct
[raravena80]: https://github.com/raravena80
[sboeuf]: https://github.com/sboeuf
[tedyu]: https://github.com/tedyu
[cmaf]: https://github.com/cmaf
[fidencio]: https://github.com/fidencio