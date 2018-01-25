> **NOTE**: CI and CD for OpenSwitch are in a state of continuous improvement. As more processes are automated, this content will expand.

The CI process starts when a code review is opened by a developer.

* Developer opens review or updates and existing review
* Zuul CI runs check job — Zuul CI adds `Verified +1` tag to review (on success)
* Zuul CI waits until review has three labels:
    - `Verified    +1`
    - `Code-Review +2`
    - `Workflow    +1`
* Zuul CI runs gate job — Zuul CI adds `Verified +2` tag to review (on success)
* Zuul CI waits until review has three labels:
    - `Verified    +2`
    - `Code-Review +2`
    - `Workflow    +1`
* Zuul CI submits review to the master branch of the repository

> **NOTE**: The check/gate jobs vary per repository. What follows is an overview. See [`infra/project-config`](https://git.openswitch.net/cgit/infra/project-config/tree/) for more information.

### Debian package repositories

* Check job — build package and run smoketest
* Gate job — build package and run smoketest

### Other repositories

* [`opx-build`](https://github.com/open-switch/opx-build)
    - Check job — build all packages and run smoketest
    - Gate job — build all packages and run smoketest
* [`opx-test`](https://github.com/open-switch/opx-test)
    - Check job — run smoketest
    - Gate job — run smoketest