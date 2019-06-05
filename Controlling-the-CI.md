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

### Known CI issue

See the [Jenkins status page](http://jenkins.katacontainers.io/view/CI%20Status).