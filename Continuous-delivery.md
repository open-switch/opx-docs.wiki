> **NOTE**: CI and CD for OpenSwitch are in a state of continuous improvement. As more processes are automated, this content will expand.

The OpenSwitch CD system uses [Concourse](https://concourse.k8s.openswitch.net/beta/dashboard).

The CD processes can be triggered by multiple events:

1. Zuul CI submits review to master branch of repository.
1. Core reviewer pushes tag to repository.

Not all repositories are triggered by all events.

### Debian Package Repositories

Debian packages are published to [Bintray](https://bintray.com/open-switch/opx-apt).

> Note: We are in the process of switching to [deb.openswitch.net](http://deb.openswitch.net). In the meanwhile, packages will continue to be published to Bintray.

Event One:

* Zuul CI submits review to master branch of repository
* Concourse CD bumps version with date and git commit sha
* Concourse CD builds and publishes package to unstable distribution on Bintray/deb.openswitch.net

Event Two:

* Core reviewer pushes tag to repository
* Concourse CD builds and publishes package to testing distribution on Bintray/deb.openswitch.net

> Note: To tag a repository correctly, use `gbp buildpackage --git-tag`. Then push the new tag to Gerrit.

Once a package has entered testing, it can be manually promoted to stable. When installers are released, a snapshot is taken of the stable distribution.

![Package Promotion](https://i.imgur.com/YsSrroV.jpg)

### opx-build

Event One:

* Zuul CI submits review to master branch of repository
* Concourse CD builds docker image `opxhub/build` and publishes to Docker Hub.