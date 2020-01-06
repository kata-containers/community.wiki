Kata currently uses two Continuous Integration (CI) systems:

- [TravisCI](https://travis-ci.org/kata-containers)

- [Jenkins](http://jenkins.katacontainers.io)

# Operation

## Travis 

Travis is triggered automatically when a user raises a PR. The behaviour is controlled by a `.travis.yml` file in the top-level directory of every repository (for example the runtime's is [here](https://github.com/kata-containers/runtime/blob/master/.travis.yml)).

## Jenkins

The Jenkins configuration and most documentation is kept in the [CI repository](https://github.com/kata-containers/ci).

### Triggering Jenkins

Jenkins is setup to trigger a CI run on all the slaves/nodes when a "magic comment" is added to a PR.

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
| `/AzurePipelines run` | (re)-trigger OBS CI ([packaging](https://github.com/kata-containers/packaging) repo only).<br/><br/>**Note:** Only works if you are a member of the `packaging` team *and* the phrase is the **only** text in the comment! |
| `/(re)test-arm` | (re)-trigger ARM architecture jobs |
| `/test-ch` | (re)-trigger Cloud Hypervisor job|
| `/test-fc` | (re)-trigger Firecracker job|
| `/(re)test-fedora` | (re)-trigger Fedora distro jobs |
| `/(re)test-nemu` | (re)-trigger NEMU hypervisor jobs |
| `/(re)test-power` | (re)-trigger POWER architecture jobs |
| `/(re)test-s390x` | (re)-trigger s390x architecture jobs |
| `/(re)test-snap` | (re)-trigger snap job (packaging repo only) |
| `/(re)test-ubuntu` | (re)-trigger Ubuntu distro jobs |

### Known CI issues

See the [Jenkins status page](http://jenkins.katacontainers.io/view/CI%20Status).