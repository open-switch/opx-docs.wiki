> **NOTE**: CI and CD for OpenSwitch are in a state of continuous improvement. As more processes are automated, these documents will be updated.

The OpenSwitch CD system uses [Concourse](https://concourse.k8s.openswitch.net/beta/dashboard).

The CD processes can be triggered by multiple events:

1. Zuul CI submits review to master branch of repository
1. Core reviewer pushes tag to repository

Not all repositories are triggered by all events.

### Debian Package Repositories

Debian packages are published to [Bintray](https://bintray.com/open-switch/opx-apt).

> Note: We are in the process of switching to [deb.openswitch.net](http://deb.openswitch.net). During this transition, packages will continue to be published to Bintray.

#### Event One

* Zuul CI submits review to master branch of repository
* Concourse CD bumps version with date and git commit sha
* Concourse CD builds and publishes package to unstable distribution on Bintray/deb.openswitch.net

#### Event Two

* Core reviewer pushes tag to repository
* Concourse CD builds and publishes package to testing distribution on Bintray/deb.openswitch.net

> Note: To tag a repository correctly, use `gbp buildpackage --git-tag`, then push the new tag to Gerrit.

Once a package has entered testing, it can be manually promoted to stable. When installers are released, a snapshot is taken of the stable distribution.

![Package Promotion](https://i.imgur.com/YsSrroV.jpg)

### opx-build

#### Event One

* Zuul CI submits a review to the master branch of the repository
* Concourse CD builds Docker image `opxhub/build` and publishes the image to the Docker Hub

# Using OPX Debian Packages

We currently use two Debian repositories. One, `dl.bintray.com/open-switch/opx-apt`, holds all open-source packages. The other, `dell-networking.bintray.com/opx-apt`, holds all closed-source packages. Multiple distributions of packages are available.

Choose the appropriate distribution for your required release.

`deb http://dell-networking.bintray.com/opx-apt unstable main`

* `unstable`: packages built from the HEAD of each repository
* `testing`: packages built from all `debian/*` tags of each repository
* `stable`: packages manually promoted from testing after passing regression
* `2.0`: packages included in the initial OPX release
* `2.X`: packages included in the **X** OPX release (change the X to your release)