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
      distribution;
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
- Chosen repo type: automated build
- Pro: The main advantage of such repos is that each published image
  is associated with its source Dockerfile
- This means one cannot manually push images built in other platforms
  to a Docker Hub automated-build repo.
- See also the doc:
  <https://docs.docker.com/docker-hub/builds/#add-and-run-a-new-build>

## Repository layout
- A seemingly common layout for such `Dockerfile`s Git repos is:
  - A branch `master` that trigger no build
  - Several **branches** (rather than **tags**) that derive from
    `master` and that can be force-pushed

## How to trigger the build (for stable images)
- Excerpt of the chosen configuration on Docker Hub:  
  [![Docker Hub config](./images/Screenshot_Docker_Hub_coq_stable_images.png)](./images/Screenshot_Docker_Hub_coq_stable_images.png)
- Reminder: the syntax of [Docker tags names](https://github.com/docker/distribution/blob/master/reference/regexp.go#L36-L37) is very limited
- One can rebuild an image (e.g. if the main `Dockerfile` in `master`
  has been changed, or if the previous build of the branch failed)
  just by force-pushing the considered branch.

## How to trigger the build (for a mathcomp `dev` image − untested)
- Assuming the same layout (a GitHub repo dedicated to Docker):
- Have a branch `dev` with a mathcomp.dev compatible `Dockerfile`
- Corresponding Docker Hub configuration (not yet tested):  
  [![Docker Hub dev config](./images/Screenshot_Docker_Hub_mathcomp-dev.png)](./images/Screenshot_Docker_Hub_mathcomp-dev.png)
- Add in the GitHub MathComp repo a Travis job, that runs only in the
  master branch, and send an HTTP POST request to Docker Hub to
  re-trigger the build of the dev Docker image
- (The Docker Hub token should be encrypted with the public key of
  Travis CI or directly stored among its private environment
  variables)
- Excerpt of the Docker Hub triggers configuration to be activated:  
  [![Docker Hub triggers config](./images/Screenshot_Docker_Hub_Triggers_to_activate.png)](./images/Screenshot_Docker_Hub_Triggers_to_activate.png)

## How to use such images in Travis CI for a custom Coq project
- Example of use: [validsdp's
  .travis.yml](https://github.com/validsdp/validsdp/blob/master/.travis.yml)
- (This config builds upon previous experiments of mine gathered in
  <https://github.com/erikmd/docker-travis-demo>)
