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

| YYYY-MM-DD |      APAC               |              EMEA               |          AMER                     | Notes
| ---------- | ----------------------- | ------------------------------- | --------------------------------- |--------
| 2023-04-03 | [fupan]                 | [c3d]                           |                                   |   |
| 2023-04-10 | [Bevisy]                |                                 | [cmaf]                            |   |
| 2023-04-17 | [jongwu]                | [snir911]                       | [dborquez]                        |   |
| 2023-04-24 | [bergwolf] [amshinde]   |                                 |                                   |   |
| 2023-05-01 | [liubin]                | [gkurz]                         | [egernst]                         |   |
| 2023-05-08 | [fupan]                 | [c3d]                           |                                   |   |
| 2023-05-15 | [Bevisy]                | [jodh-intel]                    | [cmaf]                            |   |
| 2023-05-22 | [jongwu]                | [snir911]                       | [dborquez]                        |   |
| 2023-05-29 | [bergwolf] [amshinde]   |                                 |                                   |   |
| 2023-06-05 | [liubin]                | [gkurz]                         | [egernst]                         |   |
| 2023-06-12 | [fupan]                 | [c3d]                           |                                   |   |
| 2023-06-19 | [Bevisy]                | [jodh-intel]                    | [cmaf]                            |   |
| 2023-06-26 | [jongwu]                | [snir911]                       | [dborquez]                        |   |
| 2023-07-03 | [bergwolf] [amshinde]   |                                 |                                   |   |
| 2023-07-10 | [liubin]                | [gkurz]                         | [egernst]                         |   |
| 2023-07-17 | [fupan]                 | [c3d]                           |                                   |   |
| 2023-07-24 | [Bevisy]                | [jodh-intel]                    | [cmaf]                            |   |
| 2023-07-31 | [jongwu]                | [snir911]                       | [dborquez]                        |   |
| 2023-08-07 | [bergwolf] [amshinde]   |                                 |                                   |   |
| 2023-08-14 | [liubin]                | [gkurz]                         | [egernst]                         |   |
| 2023-08-21 | [fupan]                 | [c3d]                           |                                   |   |
| 2023-08-28 | [Bevisy]                | [jodh-intel]                    | [cmaf]                            |   |
| 2023-09-04 | [jongwu]                | [snir911]                       | [dborquez]                        |   |
| 2023-09-11 | [bergwolf] [amshinde]   |                                 |                                   |   |
| 2023-09-18 | [liubin]                | [gkurz]                         | [egernst]                         |   |
| 2023-09-25 | [fupan]                 | [c3d]                           |                                   |   |

[amshinde]: https://github.com/amshinde
[bergwolf]: https://github.com/bergwolf
[Bevisy]: https://github.com/Bevisy
[c3d]: https://github.com/c3d
[cmaf]: https://github.com/cmaf
[dborquez]: https://github.com/dborquez
[egernst]: https://github.com/egernst
[gkurz]: https://github.com/gkurz
[jodh-intel]: https://github.com/jodh-intel
[jongwu]: https://github.com/jongwu
[snir911]: https://github.com/snir911
[liubin]: https://github.com/liubin
[fupan]: https://github.com/lifupan
