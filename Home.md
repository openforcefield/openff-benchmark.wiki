Welcome to the openff-benchmark wiki!

### Building a conda package

**WARNING:** This WILL overwrite existing packages if you don't update the version string! That is NEVER wanted -- If you make a bad release, increment the version and make a new one. 

**WARNING:** The workflow currently packages from the latest commit on `master`. That means that we don't know what's in the package unless it's built *immediately* after the version is updated. So proceed through these steps immediately once you begin the process. 

1. Update [`devtools/conda-recipe/meta.yaml`](https://github.com/openforcefield/openff-benchmark/blob/master/devtools/conda-recipe/meta.yaml) to have a new version string, in the format `2021.01.21.2`
2. Run the ["Pure Python Package Build"](https://github.com/openforcefield/openff-benchmark/actions?query=workflow%3A%22Pure-Python+Package+Build%22) action.
    - If successful, this will automatically upload the conda package to the `omnia` anaconda repo, under the `benchmark` label. You can verify upload [here](https://anaconda.org/omnia/openff-benchmark/files)


### Building single file installers

1. Copy the current pinned dependencies from [`devtools/prod-envs/openff-benchmark-optimization.yaml`](https://github.com/openforcefield/openff-benchmark/blob/master/devtools/prod-envs/openff-benchmark-optimization.yaml) to the `specs:` section of the [constructor's yaml](https://github.com/openforcefield/openff-benchmark/blob/master/devtools/installer-constructor/cookiecutter/%7B%7B%20cookiecutter.name%20%7D%7D-%7B%7B%20cookiecutter.release%20%7D%7D-py%7B%7B%20cookiecutter.python%20%7D%7D-%7B%7B%20cookiecutter.platform%20%7D%7D/construct.yaml)
2. Manually run the [single file installer github action](https://github.com/openforcefield/openff-benchmark/actions?query=workflow%3A%22Make+single-file+installers%22).

