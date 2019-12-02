The release manager should care about the following tasks in order to publish a new release (assuming all tests are passing):

- [ ] Manual
  - [ ] Release notes
  - [ ] Check links
  - [ ] Teammates reviews
  - [ ] Doc repo is up-to-date

- [ ] Client library
  - [ ] PyPI - update (better use virtual environments)
  - [ ] Python 2
  - [ ] Python 3
  - [ ] GitHub jar (til we publish it in Maven Central)

- [ ] Docker-hub
  - [ ] Generate MVN jar file
  - [ ] Generate and push images:
    - [ ] bscdataclay/postgres
    - [ ] bscdataclay/logicmodule
    - [ ] bscdataclay/dsjava
    - [ ] bscdataclay/pythonee v3
    - [ ] bscdataclay/pythonee v2
    - [ ] bscdataclay/dockersingularity

- [ ] Release dir
  - [ ] Check all contents/environments/examples
    - [ ] singularity
    - [ ] uninstall/install scripts
    - [ ] dClayTool
    - [ ] ...

- [ ] BSC webpage
  - [ ] Update downloadable contents
    - [ ] ZIP
    - [ ] manual