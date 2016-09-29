We use [Travis CI](https://docs.travis-ci.com) to semi-automatically deploy python-bioformats to [PyPI](https://pypi.python.org/pypi). Deployments are triggered when a [release](https://github.com/CellProfiler/python-bioformats/releases) is created via the GitHub UI. To release python-bioformats:

1. Submit a pull request appropriately incrementing the version of python-bioformats in [setup.py](https://github.com/CellProfiler/python-bioformats/blob/855f2fb7807f00ef41e6d169178b7f3d22530b79/setup.py#L35), according to [semantic versioning](http://semver.org).

2. After the pull request has been merged into master, navigate to [releases](https://github.com/CellProfiler/python-bioformats/releases).

3. Click "Draft a new release".

4. In the "Tag version" box, enter the version of python-bioformats that matches the version now in setup.py.

5. Add an appropriate title for "Release title".

6. In "Describe this release" it is helpful to summarize changes since the previous release. To see a list of commits since the previous release, go to that release's page and click on the text which reads "N commits to master since this release". Use the [1.0.9 release](https://github.com/CellProfiler/python-bioformats/releases/tag/1.0.9) as an example.

7. When finished, click "Publish release" to publish the new package to [python-bioformats on PyPI](https://pypi.python.org/pypi/python-bioformats).

If the deployment fails, look for the release [build on Travis](https://travis-ci.org/CellProfiler/python-bioformats/builds). Its name will match the tag that was just created. Output after "Deploying application" should indicate what failed.