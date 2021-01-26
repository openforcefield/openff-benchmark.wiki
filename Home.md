Welcome to the openff-benchmark wiki!

## Useful procedures

### Making a new tag or release


* Pick the new version/tag name. Tags in this repo generally follow the pattern `YYYY.MM.DD.V`, or "year-month-day-version", where version should always be `0` unless multiple releases are made on the same day. 
* Then EITHER: 
    * Use the ["Draft a new Release" Page](https://github.com/openforcefield/openff-benchmark/releases) to cut the new release, only specifying the `Tag version` field (unless you know what you're doing, it should point at `master`), or
    * Manually add a new tag to the git tree using the CLI

### Building a conda package

**WARNING:** This WILL overwrite existing packages if you don't update the version string! That is NEVER wanted -- If you make a bad release, increment the version and make a new one. 

**WARNING:** The workflow currently packages from the latest commit on `master`. That means that we don't know what's in the package unless it's built *immediately* after the version is updated. So proceed through these steps immediately once you begin the process. 

1. Update [`devtools/conda-recipe/meta.yaml`](https://github.com/openforcefield/openff-benchmark/blob/master/devtools/conda-recipe/meta.yaml) for the new release, updating the `package -> version:` and `source -> git_tag:` fields 
2. Run the ["Pure Python Package Build"](https://github.com/openforcefield/openff-benchmark/actions?query=workflow%3A%22Pure-Python+Package+Build%22) action.
    - If successful, this will automatically upload the conda package to the `omnia` anaconda repo, under the `benchmark` label. You can verify upload [here](https://anaconda.org/omnia/openff-benchmark/files)


### Building single file installers

1. Copy the current pinned dependencies from [`devtools/prod-envs/openff-benchmark-optimization.yaml`](https://github.com/openforcefield/openff-benchmark/blob/master/devtools/prod-envs/openff-benchmark-optimization.yaml) to the `specs:` section of the [constructor's yaml](https://github.com/openforcefield/openff-benchmark/blob/master/devtools/installer-constructor/cookiecutter/%7B%7B%20cookiecutter.name%20%7D%7D-%7B%7B%20cookiecutter.release%20%7D%7D-py%7B%7B%20cookiecutter.python%20%7D%7D-%7B%7B%20cookiecutter.platform%20%7D%7D/construct.yaml)
2. Manually run the [single file installer github action](https://github.com/openforcefield/openff-benchmark/actions?query=workflow%3A%22Make+single-file+installers%22).
3. Download the newly-created single-file installer from the run artifacts section of the build. This will appear a few minutes after the GitHub Action finishes running.



## Full release process

Do the following steps, completing each step fully before moving on to the next. 

* Follow instructions on **Making a new tag or release**

* Follow instructions under **Building a conda package** above, pointing to the new tag
* Update the [production environments](https://github.com/openforcefield/openff-benchmark/tree/master/devtools/prod-envs) to pin to the new `openff-benchmark` version and include any other adjustments that are needed
* Push the new production environments to anaconda.org using [this action](https://github.com/openforcefield/openff-benchmark/actions?query=workflow%3A%22Deployment+-+OpenFF+Benchmark+Prod+Environments%22)
* Follow instructions under **Building Single File Installers**
* Once the single-file installer is downloaded, navigate the the specific tag/release you're interested in (for example [here](https://github.com/openforcefield/openff-benchmark/releases/tag/2021.01.21.2)), click "Edit this release", and upload the new installer there.
* Announce the release!

