# Areas of interest

---
* [Technical areas / subsystems](#technical-areas--subsystems)
* [Hypervisors](#hypervisors)
* [Architectures](#architectures)
* [Distributions](#distributions)
* [Hardware](#hardware)
  * [GPU](#gpu)
* [Project](#project)
* [Third party projects](#third-party-projects)
* [User interests](#user-interests)
* [Repositories](#repositories)
* [Project resource owners](#project-resource-owners)
---

This page provides pointers to help you find contacts for various parts of the
project. It could be used, for example, to:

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
| tracing | [jodh-intel] [cmaf] | |
| VFIO | [devimc] | |
| Cgroups | [devimc] | |

## Hypervisors

| Area | Users | Notes |
|--|--|--|
| [ACRN] | [vijaydhanraj] [devimc] [jcvenegas] | |
| [CLH] (Cloud Hypervisor) | [sboeuf] [rbradford] [likebreath] [jcvenegas] | |
| [FC] (Firecracker) | [lifupan] [mcastelino] | |
| [QEMU] | [devimc] [jcvenegas] | |

## Architectures

| Architecture | Contacts | Notes |
|-|-|-|
| ARM64 / AARCH64 | [jongwu] [justin-he] | |
| PPC64le | [Amulyam24] [bpradipt] | |
| s390x | [Jakob-Naucke] [BbolroC] | |
| x86_64 | [amshinde], [jodh-intel] | |

## Distributions

| Distro | Contacts | Notes |
|-|-|-|
| Alpine | | |
| CentOS (stream) | | |
| [Clear Linux](https://github.com/clearlinux) | Intel Team | |
| Debian | [zhaojizhuang] | |
| Fedora | | |
| Gentoo | | |
| SUSE | | |
| Ubuntu | | |

## Hardware

### GPU

| GPU manufacturer | Contacts | Notes |
|-|-|-|
| Intel | [mythi] [eadamsintel] | |
| Nvidia | [zvonkok] [Jimmy-Xu] [flx42] | |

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
| Containerd | [egernst] [jcvenegas] | |
| CRIO | [egernst] | |
| Kubernetes / K8S | [egernst] | |

## User interests

| User | Interests | Notes |
|--|--|--|
| [amshinde] | networking, storage, agent | |
| [bergwolf] | all, agent | |
| [bpradipt] | PPC64le | |
| [chavafg] | tests, CI, K8s |
| [cmaf] | tracing, runtime | |
| [devimc] | cpu, memory constraints, hotplug, storage, VFIO, Cgroups, namespaces, SGX, PMEM, QEMU | |
|[dborquez]| metrics CI ||
| [egernst] | middleware integration / orchestration (K8s, etc) | |
| [GabyCT] | tests, CI, metrics | |
| [gnawux] | all | |
| [intelkevinputnam] | documentation | |
| [Jakob-Naucke] | s390x (IBM Z & LinuxONE) | |
| [jcvenegas] | all, memory hotplug, kernel, containerd, guest os,packaging | |
| [jodh-intel] | all, logging, tracing, static analysis, process, documentation | |
| [jon] | hypervisors, production lifecycle, networking | |
| [jongwu] | ARM64 | |
| [justin-he] | ARM64 | |
| [klynnrif] | documentation | |
| [likebreath] | Cloud-Hypervisor||
| [markdryan] | qemu, hypervisors | https://github.com/intel/govmm |
| [mcastelino]  | networking, storage | |
| [mltullis] | documentation | |
| [bpradipt] | PPC64le | |
| [Pennyzct] | ARM64 | |
| [ttx] | overall project | [OIF]. |
| [raravena80] | K8s, CI, Integrations, documentations |
| [WeiZhang555] | all, hotplug, networking, storage | |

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
| Zuul CI configuration | [ttx] | [OpenDev infra core](https://review.openstack.org/#/admin/groups/306,members) | Managed by [OIF]. |
| Packet.net metrics CI slaves |   | | https://github.com/kata-containers/ci/issues/6 |
| IBM Power8 CI slaves | [bpradipt] |  | https://github.com/kata-containers/tests/issues/1043 |
| ARM AArch64 CI slaves | [Pennyzct] | [justin-he] [jongwu] | https://github.com/kata-containers/ci/issues/30 |
| IBM s390x CI slaves | [Jakob-Naucke] |  | |
| Github management | [kata-containers/architecture-committee] [chavafg] [GabyCT] [jodh-intel]  | | Quite a few members of the Kata org have github 'power' if necessary |
| [Travis CI](https://travis-ci.org/kata-containers) | [jodh-intel] | | https://github.com/kata-containers/kata-containers/issues/22 |
| [CodeCov](https://codecov.io/gh/kata-containers) | [jodh-intel] | | |
| Zoom meetings | [ClaireMassey] | | Managed by [OIF]. |
| Slack channels | [sameo] [ClaireMassey] | | Managed by [OIF]. |
| freenode IRC channels | [jbryce] + [OpenDev IRC ops](https://git.openstack.org/cgit/openstack-infra/project-config/tree/accessbot/channels.yaml#n83) | | |
| Etherpad docs | [OpenDev infra core](https://review.openstack.org/#/admin/groups/306,members) |  | |
| [katacontainers.io website](https://katacontainers.io) and its [sources](https://github.com/kata-containers/www.katacontainers.io) | [jimmytipit], [iamweswilson], [SunnyCai1], [ClaireMassey] | | Managed by [OIF]. |
| [Twitter handle](https://twitter.com/katacontainers) ? | [ClaireMassey] | | Managed by [OIF]. |
| [Facebook page](https://www.facebook.com/KataContainers) ? | [ClaireMassey] | | Managed by [OIF].|
| [OBS](https://build.opensuse.org/project/show/home:katacontainers) | [marcov] | [jcvenegas] | http://download.opensuse.org/repositories/home:/katacontainers:/ |
| github [katabot](https://github.com/katacontainersbot) | [chavafg] | [GabyCT]  | |
| Kata docker hub | [egernst] | [mcastelino] [chavafg]  | https://hub.docker.com/u/katadocker |
| Community [activity dashboard](https://katacontainers.biterg.io) | [ttx] [ClaireMassey] ([OIF]) | | Bitergia setup managed by [OIF]. |
| packagecloud | [jcvenegas] [marcov] | [ttx] | Managed by [OIF]. |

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

[Amulyam24]: https://github.com/Amulyam24
[ariel-adam]: https://github.com/ariel-adam
[amshinde]: https://github.com/amshinde
[BbolroC]: https://github.com/BbolroC
[bergwolf]: https://github.com/bergwolf
[bpradipt]: https://github.com/bpradipt
[chavafg]: https://github.com/chavafg
[ClaireMassey]: https://github.com/ClaireMassey
[cmaf]: https://github.com/cmaf
[devimc]: https://github.com/devimc
[dborquez]: https://github.com/dborquez
[eadamsintel]: https://github.com/eadamsintel
[egernst]: https://github.com/egernst
[flx42]: https://github.com/flx42
[GabyCT]: https://github.com/GabyCT
[gnawux]: https://github.com/gnawux
[iamweswilson]: https://github.com/iamweswilson
[intelkevinputnam]: https://github.com/intelkevinputnam
[Jakob-Naucke]: https://github.com/Jakob-Naucke
[Jimmy-Xu]: https://github.com/Jimmy-Xu
[jbryce]: https://github.com/jbryce
[jcvenegas]: https://github.com/jcvenegas
[jimmytipit]: https://github.com/jimmytipit
[jodh-intel]: https://github.com/jodh-intel
[jongwu]: https://github.com/jongwu
[jon]: https://github.com/jon
[justin-he]: https://github.com/justin-he
[kata-containers/architecture-committee]: https://github.com/kata-containers/architecture-committee
[klynnrif]: https://github.com/klynnrif
[lifupan]: https://github.com/lifupan
[likebreath]: https://github.com/likebreath
[liubin]: https://github.com/
[marcov]: https://github.com/marcov
[markdryan]: https://github.com/markdryan
[mcastelino]: https://github.com/mcastelino
[mltullis]: https://github.com/mltullis
[mvincerx]: https://github.com/mvincerx
[mythi]: https://github.com/mythi
[nitkon]: https://github.com/nitkon
[OIF]: https://openinfra.dev
[Pennyzct]: https://github.com/Pennyzct
[raravena80]: https://github.com/raravena80
[rbradford]: https://github.com/rbradford
[sameo]: https://github.com/sameo
[SunnyCai1]: https://github.com/SunnyCai1
[ttx]: https://github.com/ttx
[vijaydhanraj]: https://github.com/vijaydhanraj
[WeiZhang555]: https://github.com/WeiZhang555
[zhaojizhuang]: https://github.com/zhaojizhuang
[sboeuf]: https://github.com/sboeuf
[zvonkok]: https://github.com/zvonkok
