# Kata Review Team Rota page

This Kata Containers project runs a rolling rota of members and volunteers who donate some of their time to try and assess, review and generally push along and reduce any PR backlog across the repos.

For full details of what this team does and who can join, see [the Kata Rota Process documentation](https://github.com/kata-containers/community/blob/master/Rota-Process.md).

## Finding the open PRs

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

## Finding new issues

- [Issues that have not been reviewed](https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+org%3Akata-containers+label%3Aneeds-review)

## Check or add CI stability issues

If the CI jobs has some known issues should be added in:

http://jenkins.katacontainers.io/view/CI%20Status/


## The Rota

The Rota is divided into three main regions of the world, the aim being to try and spread the reviewers availability evenly across timezones. This is not a strict rule, but if you can, please try to pair yourself up with reviewers from different timezones than yourself.

<!--
 TIP: a single [username] is enough!
-->
| YYYY-MM-DD |      APAC           |              EMEA            |          AMER            | Notes
| ---------- | --------------------| ---------------------------- | ------------------------ |--------
| 2019-05-27 |                     | [grahamwhaley]               | [GabyCT]                 | |
| 2019-06-03 | [bergwolf]          |                              | [amshinde] [gnbeyer]     | |
| 2019-06-10 |                     |                              | [egernst] [chavafg] [ganeshmaharaj] | |
| 2019-06-17 | [caoruidong]        |                              | [jcvenegas]              | |
| 2019-06-24 |                     | [jodh-intel]                 | [raravena80] [devimc]    | |
| 2019-07-01 |                     | [grahamwhaley]               | [GabyCT]                 | |
| 2019-07-08 | [bergwolf]          |                              | [amshinde] [gnbeyer]     | |
| 2019-07-15 |                     |                              | [egernst] [chavafg] [ganeshmaharaj] | |
| 2019-07-22 | [caoruidong]        |                              | [jcvenegas]              | |
| 2019-07-29 |                     | [jodh-intel]                 | [raravena80] [devimc]    | |
| 2019-08-05 |                     | [grahamwhaley]               | [GabyCT]                 | |
| 2019-08-12 | [bergwolf]          |                              | [amshinde] [gnbeyer]     | |
| 2019-08-19 |                     |                              | [egernst] [chavafg] [ganeshmaharaj] | |
| 2019-08-26 | [caoruidong]        |                              | [jcvenegas]              | |
| 2019-09-02 |                     | [jodh-intel]                 | [raravena80] [devimc]    | |
| 2019-09-09 |                     | [~grahamwhaley~]               | [GabyCT]                 | |
| 2019-09-16 | [bergwolf]          |                              | [amshinde] [~gnbeyer~]     | |
| 2019-09-23 |                     |                              | [egernst] [chavafg] [ganeshmaharaj] | |
| 2019-09-30 | [caoruidong]        |                              | [jcvenegas]              | |
| 2019-10-07 |                     | [jodh-intel]                 | [raravena80] [devimc]    | |
| 2019-10-14 |                     | [~grahamwhaley~]               | [GabyCT]                 | |
| 2019-10-21 | [bergwolf]          |                              | [amshinde] [~gnbeyer~]     | |
| 2019-10-28 |                     |                              | [egernst] [chavafg] [ganeshmaharaj] | |


[amshinde]: https://github.com/amshinde
[bergwolf]: https://github.com/bergwolf
[caoruidong]: https://github.com/caoruidong
[chavafg]: https://github.com/chavafg
[devimc]: https://github.com/devimc
[egernst]: https://github.com/egernst
[GabyCT]: https://github.com/GabyCT
[ganeshmaharaj]: https://github.com/ganeshmaharaj
[gnbeyer]: https://github.com/gabibeyer
[grahamwhaley]: https://github.com/grahamwhaley
[jcvenegas]: https://github.com/jcvenegas
[jodh-intel]: https://github.com/jodh-intel
[marcov]: https://github.com/marcov
[raravena80]: https://github.com/raravena80
[sboeuf]: https://github.com/sboeuf
[ydjainopensource]: https://github.com/ydjainopensource