# How to make changes to Zuul for Kata

Kata uses Zuul for a couple of its CI checks. The Zuul code (configs) does not live in github. If you need to make changes to Zuul, then you need to clone the source from its repo (see below), and make change submissions using Gerrit.

## Getting the source

The source can be found in the opendev repo at https://opendev.org/kata-containers/zuul-config
`git clone` it.

## Submitting changes

Changes are submitted using the `Gerrit` review system. The opendev recommended workflow is documented at https://docs.opendev.org/opendev/infra-manual/latest/developers.html#development-workflow - it is best to follow that process.

Once you have submitted a change, the review process and status can be viewed via https://review.opendev.org/#/q/status:open . You should get a link to your specific submission returned on the command line as part of the submission flow.