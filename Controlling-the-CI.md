Kata currently uses a number of Continuous Integration (CI) systems:

- [TravisCI](https://travis-ci.org/kata-containers)

- Azure

- [Jenkins](http://jenkins.katacontainers.io)

- [Zuul](https://zuul.opendev.org/t/kata-containers/builds)

- [GitHub Actions](https://github.com/kata-containers/packaging/actions)

- [CodeCov](https://codecov.io/gh/kata-containers)

# Operation

## Travis 

Travis is triggered automatically when a user raises a PR. The behaviour is controlled by a `.travis.yml` file in the top-level directory of every repository (for example the runtime's is [here](https://github.com/kata-containers/runtime/blob/master/.travis.yml)).

## Azure

The Azure CI/CD is only used for the [packaging repo](https://github.com/kata-containers/packaging), and is used to test that packaging builds work (OBS builds).

Azure CI results can be seen in the github 'Checks' tabs on the associated PR.

### Triggering Azure

Azure CI/CD triggers when a "magic comment" is added to a PR, as defined in
[the Azure Pipeline documentation](https://docs.microsoft.com/en-us/azure/devops/pipelines/repos/github?view=azure-devops&tabs=yaml#comment-triggers). Sadly it appears they keywords cannot be changed or over-ridden.

See the [specific job triggers section](#specific-job-triggers) for more details.

## Jenkins

The Jenkins configuration and most documentation is kept in the [CI repository](https://github.com/kata-containers/ci).

### Triggering Jenkins

Jenkins is setup to trigger a CI run on all the slaves/nodes when a "magic comment" is added to a PR. These magic comments are defined in the Jenkins `config.xml` files in the `<triggerPhrase>` XML element in the [CI repo](https://github.com/kata-containers/ci/tree/master/jenkins/jobs).

> **Note:**
>
> The names of individual Jenkins GitHub checks (shown at the end of a PR) are specified *inside* one of the various `config.xml` files in the `<commitStatusContext>` XML element. For example:
>
> ```sh
> $ grep commitStatusContext kata-containers-2.0-tests-ubuntu-PR-clh-containerd-k8s-minimal/config.xml
>          <commitStatusContext>jenkins-ci-ubuntu-1804-clh-containerd-k8s-e2e-minimal</commitStatusContext>
> ```
>
> This shows that although the directory for this job is called `kata-containers-2.0-tests-ubuntu-PR-clh-containerd-k8s-minimal`, the GitHub check is called `jenkins-ci-ubuntu-1804-clh-containerd-k8s-e2e-minimal`.


To trigger an initial CI run, add the text below as a comment:

```
/test
```

To trigger another test for the same PR (a subsequent or "re-test"), add the following as a comment:

```
/retest
```

#### Specific job triggers

Some jobs (such as for a particularly architecture, feature or distro) can be triggered individually, which
helps target individual CIs, and saves re-triggering all CIs and consuming more CI resource than necessary.
Current specific triggers are:

| Phrase | Triggers |
| ------ | -------- |
| `/AzurePipelines run` | (re)-trigger OBS CI called `obs-packaging-ci` ([packaging](https://github.com/kata-containers/packaging) repo only).<br/><br/>**Note:** Only works if you are a member of the `packaging` team *and* the phrase is the **only** text in the comment! |
| `/(re)test-arm` | (re)-trigger ARM architecture jobs |
| `/(re)test-centos` | (re)-trigger CentOS distro jobs |
| `/(re)test-clh` | (re)-trigger Cloud Hypervisor and Podman Cloud Hypervisor jobs|
| `/(re)test-clh-podman` | (re)-trigger Podman Cloud Hypervisor job|
| `/(re)test-debian` | (re)-trigger Debian distro jobs |
| `/(re)test-fc` | (re)-trigger Firecracker job|
| `/(re)test-fedora` | (re)-trigger Fedora distro jobs |
| `/(re)test-fedora-vsocks` | (re)-trigger Fedora VSOCKS jobs |
| `/(re)test-firecracker` | (re)-trigger Firecracker job|
| `/(re)test-ubuntu-qemu-metrics` | (re)-trigger QEMU metrics job in Kata 1.x repos |
| `/(re)test-ubuntu-metrics` | (re)-trigger metrics job in Kata 2.x repos |
| `/(re)test-nemu` | (re)-trigger NEMU hypervisor jobs |
| `/(re)test-opensuse` | (re)-trigger OpenSUSE distro jobs |
| `/(re)test-podman` | (re)-trigger podman container manager jobs |
| `/(re)test-power` | (re)-trigger POWER architecture jobs |
| `/(re)test-rhel` | (re)-trigger RHEL distro jobs |
| `/(re)test-s390x` | (re)-trigger s390x architecture jobs |
| `/(re)test-sles` | (re)-trigger SUSE SLES distro jobs |
| `/(re)test-snap` | (re)-trigger snap job (packaging repo only) |
| `/(re)test-ubuntu` | (re)-trigger Ubuntu distro jobs |
| `/(re)test-vfio` | (re)-trigger VFIO job |
| `/(re)test-virtiofs` | (re)-trigger VIRTIOFS job |
| `/zuul-recheck` | trigger Zuul Signed-off-by check |
| `/test kata-deploy` | trigger a GitHub Action `kata-deploy` test |

## Zuul

The Zuul CI is used to
[check for 'Signed-off-by' lines](https://github.com/kata-containers/community/wiki/The-SoB-check)
in PR commits, and to
[check for WIP and DNM keywords and labels](https://github.com/kata-containers/community/wiki/The-WIP-check).

Trigger phrases are detailed on the above referenced pages, and also in the
[specific job triggers section](#specific-job-triggers) above. Note, the WIP check cannot be (re)triggered
by a key phrase - it is triggered by PR edits or PR label changes.

For reference, the Kata Zuul instance configuration files can be found in
the [opendev.org repos](https://opendev.org/kata-containers/zuul-config)

For more information on how to make changes to the Kata Zuul setup, see the [[HowToChangeZuul|HowToChangeZuul]] page.

## GitHub Actions

Kata uses GitHub Actions in the
[packaging](https://github.com/kata-containers/packaging) and
[kata-containers](https://github.com/kata-containers/kata-containers) repos.

### Packaging Actions

The packaging repo uses the actions defined in
[this file](https://github.com/kata-containers/packaging/blob/master/.github/workflows/kata-deploy-test.yaml)
to test [kata-deploy](https://github.com/kata-containers/packaging/tree/master/kata-deploy).

The actions uses the Action code from
[the `slash-command-action` repo](https://github.com/kata-containers/slash-command-action)
to look for trigger phrases.

The trigger phrase is `/test kata-deploy`.

### Kata-Containers actions

The packaging repo uses the actions defined in
[this file](https://github.com/kata-containers/kata-containers/blob/master/.github/workflows/main.yaml)
to build and upload the release artifacts (that is, to 'make a release' onto the GitHub runtime repo Releases tab).

This action is triggered by the pushing of a new tag to the repo. There are no trigger phrases to invoke this action.

## CodeCov

Kata Containers runs [CodeCov](https://codecov.io/gh/kata-containers) on PRs across a number of the repos.
CodeCov is run as one of the final actions of the [Jenkins CI runs](https://github.com/kata-containers/tests/blob/master/.ci/jenkins_job_build.sh).

There is no separate trigger phrase to invoke CodeCov on PRs for Kata.

## Known CI issues

See the [Jenkins status page](http://jenkins.katacontainers.io/view/CI%20Status).