# Docker Hub for Coq: experiments feedback

## Motivation
- The motivation of these experiments came when working on the CI
  configuration of the [validsdp](https://github.com/validsdp/validsdp)
  project, which relies on many dependencies.
- Preparing a Coq+MathComp Docker image was then a solution to make it
  test-compile within a single Travis CI job. The test-build of
  validsdp now takes no more than 15 minutes.
- (Beyond CI purposes, it can also be nice to fetch a Coq+MathComp
  Docker image and quickly do some tests with a given version of Coq)

## Need for a GitHub repo
- Some projects choose to add the `Dockerfile` directly in the main
  code repo
- It actually seems better, at least for stable images, to use a
  separate GitHub only dedicated to storing the `Dockerfile`s.
  Indeed, despite the fact the "underlying upstream code" is frozen
  for these images, we may want to trigger a rebuild of the images:
    - either to benefit from the security updates of the chosen Linux
      distribution  
      [(see also the remark below)](#remark)
    - or to improve the Docker image by adding an APT-or-so package;
    - or to fix a pseudo-compilation bug that may occur if there is a
      network issue, e.g. in
      [this build](https://hub.docker.com/r/erikmd/coq/builds/bnvuvdkaufm9wxwydvrfrh/).

  In this case it is easier to do a
  `git commit [--amend …] && git push --force-with-lease` in the repo
  dedicated to the `Dockerfile`s, rather than adding a commit in the
  main source code repo.
- The present repo follows this idea, and the two files at stake are [coq/Dockerfile](https://github.com/erikmd/coq-images/blob/master/coq/Dockerfile) and [mathcomp/Dockerfile](https://github.com/erikmd/coq-images/blob/master/mathcomp/Dockerfile)

## Base image
- Chosen: `debian:9` (the same distribution chosen in
  [ocaml/opam](https://hub.docker.com/r/ocaml/opam/) latest image, see
  also <https://github.com/ocaml-attic/opam-dockerfiles>)
- Not chosen for the base image:
  - [ocaml/opam](https://hub.docker.com/r/ocaml/opam/) (read-only repo)
  - [ocaml/opam2](https://hub.docker.com/r/ocaml/opam2/) (many OCaml switches, but don't support OCaml 4.02.3 anymore)

## Need for a Docker registry
- Chosen: Docker Hub (this is not the only existing registry; e.g.:
  [quay.io](https://quay.io/), the [GitLab container
  registry](https://docs.gitlab.com/ee/user/project/container_registry.html))
- Pro: default registry, implying **the name of Docker images is
  shorter**
- Pro: no a priori repo size limit, contrary to gitlab.com
- Pro: **automated build** feature (formerly known as trusted build)
- Pro: beyond user accounts, one can create **organization accounts**
- Con: with the free plan, only 1 parallel build 

## Creation of a Docker Hub repo
- Chosen repo type for stable images: automated build
- Pro: The main advantage of such repos is that each published image
  is associated with its source Dockerfile
- This means one cannot manually push images built in other platforms
  to a Docker Hub automated-build repo.
- See also the doc:
  <https://docs.docker.com/docker-hub/builds/#add-and-run-a-new-build>

### Remark
Docker Hub also supports the automatic rebuild of children images
to address the issue of taking security updates into account:  
[![Docker Hub repository links](./images/Screenshot_Docker_Hub_repository_links.png)](./images/Screenshot_Docker_Hub_repository_links.png)

## Repository layout
- A seemingly common layout for such `Dockerfile`s Git repos is:
  - A branch `master` that trigger no build
  - Several **branches** (rather than **tags**) that derive from
    `master` and that can be force-pushed

**Update (2018-11-17):** I have developed a dedicated python3 tool to help maintaining one such Git repository: [docker-hub-helper](https://github.com/erikmd/docker-hub-helper) (for example, it suffices to run `dhh rebase --all --repo=.` to rebase all local branches of the considered repository on `master`).

## How to trigger the build (for stable images)
- Excerpt of the chosen configuration on Docker Hub:  
  [![Docker Hub config](./images/Screenshot_Docker_Hub_coq_stable_images.png)](./images/Screenshot_Docker_Hub_coq_stable_images.png)
- Reminder: the syntax of [Docker tags names](https://github.com/docker/distribution/blob/master/reference/regexp.go#L36-L37) is very limited
- One can rebuild an image (e.g. if the main `Dockerfile` in `master`
  has been changed, or if the previous build of the branch failed)
  just by force-pushing the considered branch.

**Update (2018-10-31):** the configuration above is not compatible with the [repository links](https://docs.docker.com/docker-hub/builds/#repository-links) feature, which [requires that build rules don't contain regexps](https://github.com/docker/hub-feedback/issues/518#issuecomment-166698973).  

## How to trigger the build (for a mathcomp-dev image - untested)
- To benefit from the Docker infrastructure directly in the mathcomp
  Travis CI config (and avoid compiling mathcomp twice, once in the CI
  and another time in Docker Hub or so), one could replace the
  standard Travis CI build of mathcomp-dev with a Docker build in
  Travis CI such that, in case of success, the Docker image is pushed
  to the Docker registry.
- This approach would be of course incompatible with the automated
  build feature of Docker Hub (that prevents from manually pushing a
  Docker image from the outside).
- So there would be two possible solutions: only use a single Docker
  Hub repo in manual mode; or rather use 2 Docker Hub repos, e.g.:
  - mathcomp/mathcomp:1.7.0 (in automated build mode)
  - mathcomp/mathcomp-dev:latest (in manual mode)
- In this case, it is unneeded to put the corresponding `Dockerfile`
  in a separated repo, nor send a HTTP POST request to Docker Hub to
  trigger the `dev` build, as it will be directly handled by the CI
  with the latest version of the sources.
- (As usual, the tokens that may be required to communicate with the
  external service should be encrypted or directly stored among the
  Travis CI private environment variables.)

**Update (2018-10-31):** As another possible solution, the `mathcomp/mathcomp:1.7.0_coq-dev` build could be automatically started using the [repository links](https://docs.docker.com/docker-hub/builds/#repository-links) feature, after the nightly build of `coqorg/coq:dev`.

## How to use such images in Travis CI for a custom Coq project
- Example of use: [validsdp's
  .travis.yml](https://github.com/validsdp/validsdp/blob/master/.travis.yml)
- Other example (using [docker-coq](https://github.com/coq-community/docker-coq/)): https://github.com/coq-community/paramcoq
- See also the [docker-coq CI config templates](https://github.com/coq-community/docker-coq/wiki/CI-setup)

## Additional things that have been implemented in [docker-coq](https://github.com/coq-community/docker-coq/)
- Add the `coq-bignums` opam package
- Add an `ENTRYPOINT` and a `CMD` directive
- Support of [OPAM 2](http://opam.ocaml.org/blog/opam-2-0-0-repo-upgrade-roadmap/#So-what-will-happen-on-September-17th)
- See also https://github.com/coq/coq/issues/7753