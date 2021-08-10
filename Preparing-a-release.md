# Release management

* We use [semantic versioning](https://semver.org) MAJOR.MINOR.PATCH (i.e., briefly, major revision changes whenever the API changes in backwards-incompatible manner, MINOR changes for new features, PATCH changes for fixes that correct functionality; as long as MAJOR == 0, we can break the API with increasing MINOR.)
* Releases are cut from the master branch and tagged with *MAJOR.MINOR.PATCH* (note: the release tag *determines* the tag because we use [versioneer](https://github.com/warner/python-versioneer/blob/master/INSTALL.md#post-installation-usage), which obtains the release number from the git tag). We do from the master branch:
    1. `git tag <major>.<minor>.<patch>`
    2. `python setup.py sdist bdist_wheel`
    3. check with `twine check dist/*`
    3. `twine upload dist/*`
     
* Note: the tags need to be pushed to GitHub with `git push --tags`. (You can add text to the [releases on GitHub](https://github.com/MDAnalysis/membrane-curvature/releases).) 
* Packages are published from the tagged (pip package, conda package (TODO), tar balls on GitHub)
* Docs are managed on ReadTheDocs and automatically update.

# Future enhancements
* Zenodo archival
* conda release
