# Release Checklist

## Before major releases

- [ ] Ensure zenodo.json and .mailmap are upto date.
- [ ] Ensure What's New have been finalised at feature freeze time, including author info from updated .mailmap.
- [ ] Do a conda-forge build for at least one of the release candidates.
- [ ] Check license end year and update if needed.

## Before release candidates

- [Feature Freeze Checklist](https://github.com/sunpy/sunpy/wiki/Core%3A-Feature-Freeze-Checklist)

**All of the following assumes that you are on the release branch and not main (`X.Y` e.g `1.0`)**

## For all normal releases

Set the release version environment variable:

```bash
export SUNPY_VERSION="X.Y.Z"
```

- [x] Update the changelog using [towncrier](https://pypi.org/project/towncrier/) (not for rc releases):

```bash
towncrier build --version $SUNPY_VERSION
```

**if it's a rc release do not do this**, the changelog is only rendered automatically in the documentation for pre-releases.

- [x] Commit the changes

```bash
git add .
git commit -m "Release v$SUNPY_VERSION"
```

- [x] Push directly to the release branch on SunPy

```bash
git push upstream X.Y
```

- [x] Check that the [GitHub actions build](https://github.com/sunpy/sunpy/actions) passes on last commit on the branch (including the wheel builds).
- [x] Test that [readthedocs build](https://readthedocs.org/projects/sunpy/builds/) is building the documentation correctly on the branch.

If you need to fix anything do so on the branch and forward port to main as need be (to reduce the CI builds).

- [x] Tag on and push (the tag is the full version number preceded by a `v`)

```bash
git checkout X.Y
git tag -a v$SUNPY_VERSION -m "Releasing version v$SUNPY_VERSION"
git push --follow-tags upstream v$SUNPY_VERSION
```

This triggers the GitHub Actions release pipeline which will build and test the wheels and dist then upload them to PyPi for you.

If there is an issue at this step, either fix in the main sunpy repo, or a fix to the [github actions workflows repo](https://github.com/OpenAstronomy/github-actions-workflows) may be needed.
Since we use tags you will need to update the tag and force push it.
This will (re)start the tag job on [GitHub Actions](https://github.com/sunpy/sunpy/actions)

- [ ] Update the conda forge [sunpy-feedstock repo](https://github.com/conda-forge/sunpy-feedstock), the bot will do it (normally) but can be slow. **For release candidates** follow the [instructions for doing a pre-release on conda-forge](https://conda-forge.org/docs/maintainer/knowledge_base.html#pre-release-builds).

## After Release

- [ ] Make sure all builds of sunpy are complete and uploaded (conda-forge and wheels)
- [ ] Create the release on GitHub releases, copy the changelog into the description. The following pandoc command will convert it to markdown: `pandoc --wrap=none -t markdown_strict CHANGELOG.rst > changelog.md`, which can then be copy-pasted from.
- [ ] Ensure the tag has built on read the docs and the "stable" marker has been updated. **Ensure that all the gallery examples have built correctly, restart the build if not**.
- [ ] Close milestone associated with the release on the [milestones page](https://github.com/sunpy/sunpy/milestones)
- [ ] Open an extra milestone for the version after, we want to keep two future versions milestone active.

_For a major release:_

- [ ] cherry-pick the commit where the changelog was rendered to the main branch.
- [ ] Add the new release to the CRON CI at https://github.com/sunpy/sunpy/blob/main/.github/workflows/scheduled_builds.yml
- [ ] Update the major version shown on https://sunpy.org/ in the [sunpy.org repo](https://github.com/sunpy/sunpy.org).
- [ ] Add a new [label](https://github.com/sunpy/sunpy/labels) called "backport x.y", and if releasing a x.0 version remove old backport labels.
- [ ] Update the dates in the [release calendar](https://github.com/sunpy/sunpy/wiki/Core%3A-Release-Calendar) with the actual release date

## Announcements

### Social media

Post to:

- [ ] Mastodon

```text
We are pleased to announce the latest release of the SunPy core library - version X.Y.Z. A Python package for solar physics research. For more information about what's included in this release see [What’s New in sunpy X.Y? — sunpy X.Y documentation 2](https://docs.sunpy.org/en/stable/whatsnew/X.Y.html).

[Attach a picture from the what's new]
```

### Email

- [ ] Post release announcement to [OpenAstronomy discourse](https://community.openastronomy.org/c/sunpy/5)

- [ ] For release candidates and major releases, also post to:

  - [Helionauts forum](https://helionauts.org/)
  - [Python in Heliophysics mailing list](https://heliopython.org/contact/)

- [ ] For major releases, also post to:
  - [UKSP mailing list](https://www.uksolphys.org/news/newsletter-archive/)
  - [Solar news mailing list](https://solarnews.nso.edu/)

```text
Message
-------

The SunPy Project is pleased to announce the latest release of `sunpy`, version X.Y.

In this major release new features include:

- A
- B
- C
- D

There are also plenty of bug fixes, documentation improvements, and several removals of deprecated functionality.

The full what’s new can be found at [What’s New in sunpy X.Y? — sunpy X.Y documentation 2](https://docs.sunpy.org/en/stable/whatsnew/X.Y.html), and the full changelog at [Full Changelog — sunpy X.Y documentation](https://docs.sunpy.org/en/stable/whatsnew/changelog.html).

To update you can run either:

“pip install --upgrade sunpy” (for pip users)
“conda update sunpy” (for conda users)

:clap: Finally, we would like to give a shout out to new contributors to sunpy for this major release: < list all names >.

SunPy is a community powered project, and would not exist without continual input from contributors around the world!
```
