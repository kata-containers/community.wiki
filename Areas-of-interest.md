* [Areas of interest](#areas-of-interest)
* [Repo points of contact](#repo-points-of-contact)
* [Resource owners](#resource-owners)

---

# Areas of interest

The table below lists users along with (some of) their areas of interest.

This could be used for example to:

- get help on a particular subject
- to decide which users to add as explicit reviewers on a particular type of PR

Feel free to update! :smile:

| User | Interests | Notes |
|--|--|--|
| [amshinde][amshinde] | networking, storage, agent | |
| [bergwolf][bergwolf] | all, agent | |
| [chavafg][chavafg] | tests, CI, K8s |
| [devimc][devimc] | cpu, memory constraints, hotplug, storage | |
| [egernst][egernst] | middleware integration / orchestration (K8s, etc) | |
| [GabyCT][GabyCT] | tests, CI |
| [gnawux][gnawux] | all | |
| [grahamwhaley][grahamwhaley] | PnP ("Power and Performance"), metrics, CI |
| [intelkevinputnam][intelkevinputnam] | documentation | |
| [jcvenegas][jcvenegas] | all, memory hotplug, kernel, containerd, guest os,packaging | |
| [jodh-intel][jodh-intel] | all, logging, tracing, static analysis, process, documentation | |
| [jon][jon] | hypervisors, production lifecycle, networking | |
| [jongwu][jongwu] | ARM64 | |
| [justin-he][justin-he] | ARM64 | |
| [klynnrif][klynnrif] | documentation | |
| [markdryan][markdryan] | qemu, hypervisors | https://github.com/intel/govmm |
| [mcastelino][mcastelino] | networking, storage | |
| [mltullis][mltullis] | documentation | |
| [bpradipt][bpradipt] | PPC64le | |
| [Pennyzct][Pennyzct] | ARM64 | |
| [rbradford][rbradford] | qemu, hypervisors | https://github.com/intel/govmm |
| [sboeuf][sboeuf] | all, agent, CRIO | |
| [ttx][ttx] | overall project | |
| [raravena80][raravena80] | K8s, CI, Integrations, documentations |
| [WeiZhang555][WeiZhang555] | all, hotplug, networking, storage | |
| [ydjainopensource][ydjainopensource] | zSeries | |

---

# Repo points of contact

The table below lists users who are a good "point of contact" (first person to ask) about particular repositories. They are also all maintainers for the repositories in question.

| Repo | Main points of contact | Notes |
|-|-|-|
| [ci] | [chavafg], [grahamwhaley] | |
| [community] | [jodh-intel], [grahamwhaley], [annabellebertooch] | |
| [documentation] | [jodh-intel], [egernst], [grahamwhaley] | |
| [kata] | [jodh-intel], [grahamwhaley], [gnawux] | |
| [kata-agent] | [bergwolf], [sboeuf], [jodh-intel], [amshinde] | |
| [kata-ksm-throttler] | [jcvenegas], [sboeuf], [jodh-intel] | |
| [kata-proxy] | [bergwolf], [sboeuf], [jodh-intel] | |
| [kata-runtime] | [bergwolf], [sboeuf], [jodh-intel], [amshinde] | |
| [kata-shim] | [bergwolf], [sboeuf], [jodh-intel], [amshinde] | |
| [osbuilder] | [bergwolf], [jcvenegas], [jodh-intel] | |
| [tests] | [chavafg], [GabyCT], [devimc], [jodh-intel] | |
| [packaging] | [jcvenegas], [devimc], [jodh-intel], [nitkon] | |

[kata-agent]: https://github.com/kata-containers/agent
[kata-ksm-throttler]: https://github.com/kata-containers/ksm-throttler
[kata-proxy]: https://github.com/kata-containers/proxy
[kata-runtime]: https://github.com/kata-containers/runtime
[kata-shim]: https://github.com/kata-containers/shim

[ci]: https://github.com/kata-containers/ci
[community]: https://github.com/kata-containers/community
[documentation]: https://github.com/kata-containers/documentation
[kata]: https://github.com/kata-containers/kata-containers
[osbuilder]: https://github.com/kata-containers/osbuilder
[packaging]: https://github.com/kata-containers/packaging
[tests]: https://github.com/kata-containers/tests

[alicefr]: https://github.com/alicefr
[amshinde]: https://github.com/amshinde
[bergwolf]: https://github.com/bergwolf
[chavafg]: https://github.com/chavafg
[devimc]: https://github.com/devimc
[egernst]: https://github.com/egernst
[GabyCT]: https://github.com/GabyCT
[ClaireMassey]: https://github.com/ClaireMassey
[gnawux]: https://github.com/gnawux
[grahamwhaley]: https://github.com/grahamwhaley
[intelkevinputnam]: https://github.com/intelkevinputnam
[jbryce]: https://github.com/jbryce
[jcvenegas]: https://github.com/jcvenegas
[jodh-intel]: https://github.com/jodh-intel
[jon]: https://github.com/jon
[jongwu]: https://github.com/jongwu
[jschintag]: https://github.com/jschintag
[justin-he]: https://github.com/justin-he
[kata-containers/architecture-committee]: https://github.com/kata-containers/architecture-committee
[klynnrif]: https://github.com/klynnrif
[marcov]: https://github.com/marcov
[markdryan]: https://github.com/markdryan
[mcastelino]: https://github.com/mcastelino
[mltullis]: https://github.com/mltullis
[nitkon]: https://github.com/nitkon
[Pennyzct]: https://github.com/Pennyzct
[raravena80]: https://github.com/raravena80
[rbradford]: https://github.com/rbradford
[sameo]: https://github.com/sameo
[sboeuf]: https://github.com/sboeuf
[ttx]: https://github.com/ttx
[tuan-hoang1]: https://github.com/tuan-hoang1
[WeiZhang555]: https://github.com/WeiZhang555
[ydjainopensource]: https://github.com/ydjainopensource
[bpradipt]: https://github.com/bpradipt

# Resource owners

| What | Primary Owner | Others | Notes |
| ---- | ------------- | ------- | ------ |
| [Jenkins Master](http://jenkins.katacontainers.io) | [chavafg] | [GabyCT] [grahamwhaley] | VM hosted on Vexxhost |
| Jenkins vexxhost slaves | [chavafg]  | [GabyCT] | |
| Jenkins Azure slaves | [chavafg] | [egernst]  | |
| Zuul CI configuration | [grahamwhaley] [ttx] | [OpenDev infra core](https://review.openstack.org/#/admin/groups/306,members) | |
| Packet.net metrics CI slaves | [grahamwhaley]  | | https://github.com/kata-containers/ci/issues/6 |
| IBM Power8 CI slaves | [bpradipt] | [grahamwhaley] | https://github.com/kata-containers/tests/issues/1043 |
| ARM AArch64 CI slaves | [Pennyzct] | [ justin-he] [jongwu] | https://github.com/kata-containers/ci/issues/30 |
| IBM S390 CI slaves | [alicefr], [jschintag], [tuan-hoang1] | [chavafg] | **Add other IBM folks to the list **  https://github.com/kata-containers/kata-containers/issues/33 |
| Github management | [kata-containers/architecture-committee] [chavafg] [grahamwhaley] [jodh-intel]  | | Quite a few members of the Kata org have github 'power' if necessary |
| [Travis CI](https://travis-ci.org/kata-containers) | [jodh-intel] | | https://github.com/kata-containers/kata-containers/issues/22 |
| [CodeCov](https://codecov.io/gh/kata-containers) | [jodh-intel] | | |
| Zoom meetings | [ClaireMassey] | | |
| Slack channels | [sameo] [ClaireMassey] | | |
| freenode IRC channels | [jbryce] + [OpenDev IRC ops](https://git.openstack.org/cgit/openstack-infra/project-config/tree/accessbot/channels.yaml#n83) | | |
| Etherpad docs | [OpenDev infra core](https://review.openstack.org/#/admin/groups/306,members) |  | |
| [Website](https://katacontainers.io) | [ClaireMassey] | | |
| [Twitter handle](https://twitter.com/katacontainers) ? | [ClaireMassey] | | |
| [Facebook page](https://www.facebook.com/KataContainers) ? | [ClaireMassey] | | |
| [OBS](https://build.opensuse.org/project/show/home:katacontainers) | [marcov] | [jcvenegas] | http://download.opensuse.org/repositories/home:/katacontainers:/ |
| github [katabot](https://github.com/katacontainersbot) | [chavafg] | [grahamwhaley]  | |
| Kata docker hub | [egernst] | [mcastelino] [chavafg]  | https://hub.docker.com/u/katadocker |
| Community [activity dashboard](https://katacontainers.biterg.io) | [ttx] [ClaireMassey] | | Run by Bitergia |
| packagecloud | [jcvenegas] [marcov] | [ttx] | |
