# Areas of interest

---
* [Technical areas / subsystems](#technical-areas--subsystems)
* [Hypervisors](#hypervisors)
* [Architectures](#architectures)
* [Project](#project)
* [Third party projects](#third-party-projects)
* [User interests](#user-interests)
* [Repositories](#repositories)
* [Project resource owners](#project-resource-owners)
---

This page provides pointers to help you find contacts for various parts of the
porject. It could be used, for example, to:

- Get help on a particular subject.
- To decide which users to add as explicit reviewers on a particular type of PR.

Feel free to update! :smile:

## Technical areas / subsystems

| Area | Users | Notes |
|--|--|--|
| configuration | [jodh-intel] | |
| CPU constraints | [devimc] | |
| hotplug | [devimc] [jcvenegas] [WeiZhang555] | |
| kernel | [jcvenegas] | |
| logging | [jodh-intel] | |
| memory constraints | [devimc] | |
| networking | [amshinde] [jon] [mcastelino] [WeiZhang555] | | 
| storage | [amshinde] [devimc] [WeiZhang555] | |
| tracing | [jodh-intel] | |
| VFIO | [devimc] | |
| Cgroups | [devimc] | |

## Hypervisors 

| Area | Users | Notes |
|--|--|--|
| [ACRN] | [vijaydhanraj] [devimc] [jcvenegas] | |
| [CLH] (Cloud Hypervisor) | [sboeuf] | |
| [FC] (Firecracker) | [lifupan] [mcastelino] | |
| [QEMU] | [devimc] [jcvenegas] | |

## Architectures

| Architecture | Contacts | Notes |
|-|-|-|
| ARM64 / AARCH64 | [jongwu] [justin-he] | |
| os390x / zSeries | [jschintag] [ydjainopensource] | | 
| PPC64le | [bpradipt] | |
| x86_64 | [amshinde] | |

## Project

Topics relating to the overall project.

| Area | Contacts | Notes |
|-|-|-|
| issues | [ariel-adam] [amshinde] [jodh-intel] | |
| PRs | [amshinde] [jodh-intel] | |
| process | [egernst] [jodh-intel] | |

## Third party projects 

Middleware, integration, orchestration, *etc*.

| Project | Contacts | Notes |
|-|-|-|
| Containerd | [chavafg] [egernst] [jcvenegas] | |
| CRIO | [chavafg] [egernst] | |
| Kubernetes / K8S | [chavafg] [egernst] | |

## User interests

| User | Interests | Notes |
|--|--|--|
| [amshinde][amshinde] | networking, storage, agent | |
| [bergwolf][bergwolf] | all, agent | |
| [bpradipt][bpradipt] | PPC64le | |
| [chavafg][chavafg] | tests, CI, K8s |
| [devimc][devimc] | cpu, memory constraints, hotplug, storage, VFIO, Cgroups, namespaces, SGX, PMEM, QEMU | |
| [egernst][egernst] | middleware integration / orchestration (K8s, etc) | |
| [GabyCT][GabyCT] | tests, CI, PnP ("Power and Performance"), metrics | |
| [gnawux][gnawux] | all | |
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

## Repositories

The table below lists users who are a good "point of contact" (first person to
ask) about particular repositories. They are also all maintainers for the
repositories in question.

| 1.x Repo | 2.x Repo | Contacts | Notes |
|-|-|-|-|
| [agent] | [kata-containers] | [amshinde] [bergwolf] [jodh-intel] [lifupan] [liubin] | |
| [ci] | [ci] | [chavafg] [GabyCT] | |
| [community] | [community] | [jodh-intel] [gnawux] | |
| [documentation] | [kata-containers] | [amshinde] [egernst] [jodh-intel] [mvincerx] | |
| n/a | [kata-containers] | [amshinde] [bergwolf] [chavafg] [gnawux] [jodh-intel]  | |
| [ksm-throttler] | [ksm-throttler] | [jcvenegas] [jodh-intel] | |
| [osbuilder] | [kata-containers] |[bergwolf] [jcvenegas] [jodh-intel] | |
| [packaging] | [kata-containers] |[jcvenegas] [devimc] [jodh-intel] [nitkon] | |
| [proxy] | n/a | [bergwolf] [sboeuf] [jodh-intel] | |
| [runtime] | [kata-containers] | [bergwolf] [sboeuf] [jodh-intel] [amshinde] | |
| [shim] | n/a | [bergwolf] [sboeuf] [jodh-intel] [amshinde] | |
| [tests] | [tests] | [chavafg] [GabyCT] [devimc] [jodh-intel] | Conformance, functional, integration, metrics, stress, and PnP ("Power and Performance") tests | 

## Project resource owners

| What | Primary Owner | Others | Notes |
| ---- | ------------- | ------- | ------ |
| [Jenkins Master](http://jenkins.katacontainers.io) | [chavafg] | [GabyCT] | VM hosted on Vexxhost |
| Jenkins vexxhost slaves | [chavafg]  | [GabyCT] | |
| Jenkins Azure slaves | [chavafg] | [egernst]  | |
| Zuul CI configuration | [ttx] | [OpenDev infra core](https://review.openstack.org/#/admin/groups/306,members) | |
| Packet.net metrics CI slaves | [GabyCT]  | | https://github.com/kata-containers/ci/issues/6 |
| IBM Power8 CI slaves | [bpradipt] | [GabyCT] | https://github.com/kata-containers/tests/issues/1043 |
| ARM AArch64 CI slaves | [Pennyzct] | [justin-he] [jongwu] | https://github.com/kata-containers/ci/issues/30 |
| IBM S390 CI slaves | [alicefr], [jschintag], [tuan-hoang1] | [chavafg] | **Add other IBM folks to the list **  https://github.com/kata-containers/kata-containers/issues/33 |
| Github management | [kata-containers/architecture-committee] [chavafg] [GabyCT] [jodh-intel]  | | Quite a few members of the Kata org have github 'power' if necessary |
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
| github [katabot](https://github.com/katacontainersbot) | [chavafg] | [GabyCT]  | |
| Kata docker hub | [egernst] | [mcastelino] [chavafg]  | https://hub.docker.com/u/katadocker |
| Community [activity dashboard](https://katacontainers.biterg.io) | [ttx] [ClaireMassey] | | Run by Bitergia |
| packagecloud | [jcvenegas] [marcov] | [ttx] | |

[agent]: https://github.com/kata-containers/agent
[ci]: https://github.com/kata-containers/ci
[community]: https://github.com/kata-containers/community
[documentation]: https://github.com/kata-containers/documentation
[kata-containers]: https://github.com/kata-containers/kata-containers
[ksm-throttler]: https://github.com/kata-containers/ksm-throttler
[osbuilder]: https://github.com/kata-containers/osbuilder
[packaging]: https://github.com/kata-containers/packaging
[proxy]: https://github.com/kata-containers/proxy
[runtime]: https://github.com/kata-containers/runtime
[shim]: https://github.com/kata-containers/shim
[tests]: https://github.com/kata-containers/tests

[ACRN]: https://github.com/projectacrn/acrn-hypervisor
[CLH]: https://github.com/cloud-hypervisor/cloud-hypervisor
[FC]: https://github.com/firecracker-microvm/firecracker
[QEMU]: https://www.qemu.org/

[alicefr]: https://github.com/alicefr
[ariel-adam]: https://github.com/ariel-adam
[amshinde]: https://github.com/amshinde
[bergwolf]: https://github.com/bergwolf
[bpradipt]: https://github.com/bpradipt
[chavafg]: https://github.com/chavafg
[ClaireMassey]: https://github.com/ClaireMassey
[devimc]: https://github.com/devimc
[egernst]: https://github.com/egernst
[GabyCT]: https://github.com/GabyCT
[gnawux]: https://github.com/gnawux
[intelkevinputnam]: https://github.com/intelkevinputnam
[jbryce]: https://github.com/jbryce
[jcvenegas]: https://github.com/jcvenegas
[jodh-intel]: https://github.com/jodh-intel
[jongwu]: https://github.com/jongwu
[jon]: https://github.com/jon
[jschintag]: https://github.com/jschintag
[justin-he]: https://github.com/justin-he
[kata-containers/architecture-committee]: https://github.com/kata-containers/architecture-committee
[klynnrif]: https://github.com/klynnrif
[lifupan]: https://github.com/lifupan
[liubin]: https://github.com/
[marcov]: https://github.com/marcov
[markdryan]: https://github.com/markdryan
[mcastelino]: https://github.com/mcastelino
[mltullis]: https://github.com/mltullis
[mvincerx]: https://github.com/mvincerx
[nitkon]: https://github.com/nitkon
[Pennyzct]: https://github.com/Pennyzct
[raravena80]: https://github.com/raravena80
[rbradford]: https://github.com/rbradford
[sameo]: https://github.com/sameo
[sboeuf]: https://github.com/sboeuf
[ttx]: https://github.com/ttx
[tuan-hoang1]: https://github.com/tuan-hoang1
[vijaydhanraj]: https://github.com/vijaydhanraj
[WeiZhang555]: https://github.com/WeiZhang555
[ydjainopensource]: https://github.com/ydjainopensource
