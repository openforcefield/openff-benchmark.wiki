Welcome to the openff-benchmark wiki!

### Building a conda package

**WARNING:** This WILL overwrite existing packages if you don't update the version string! That is NEVER wanted -- If you make a bad release, increment the version and make a new one. 

**WARNING:** The workflow currently packages from the latest commit on `master`. That means that we don't know what's in the package unless it's built *immediately* after the version is updated. So proceed through these steps immediately once you begin the process. 

1. Update [`devtools/conda-recipe/meta.yaml`](https://github.com/openforcefield/openff-benchmark/blob/master/devtools/conda-recipe/meta.yaml) to have a new version string, in the format `2021.01.21.2`
2. Run the ["Pure Python Package Build"](https://github.com/openforcefield/openff-benchmark/actions?query=workflow%3A%22Pure-Python+Package+Build%22) action.
    - If successful, this will automatically upload the conda package to the `omnia` anaconda repo, under the `benchmark` label. You can verify upload [here](https://anaconda.org/omnia/openff-benchmark/files)

