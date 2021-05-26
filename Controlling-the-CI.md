Kata currently uses a number of Continuous Integration (CI) systems:

- [Jenkins](http://jenkins.katacontainers.io)

- [GitHub Actions](https://github.com/kata-containers/packaging/actions)


# Operation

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
| `/(re)test-debian` | (re)-trigger Debian distro jobs |
| `/(re)test-fc` | (re)-trigger Firecracker job|
| `/(re)test-fedora` | (re)-trigger Fedora distro jobs |
| `/(re)test-ubuntu-metrics` | (re)-trigger metrics job in Kata 2.x repos |
| `/(re)test-s390x` | (re)-trigger s390x architecture jobs |
| `/(re)test-snap` | (re)-trigger snap job (packaging repo only) |
| `/(re)test-ubuntu` | (re)-trigger Ubuntu distro jobs |
| `/(re)test-vfio` | (re)-trigger VFIO job |
| `/(re)test-clh-k8s-containerd` | (re)-trigger clh VIRTIOFS job |
| `/test kata-deploy` | trigger a GitHub Action `kata-deploy` test |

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

## Known CI issues

See the [Jenkins status page](http://jenkins.katacontainers.io/view/CI%20Status).