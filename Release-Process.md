# Confirm CI on main branch

Confirm that the latests CI job is passing on the repo's main branch:

https://github.com/spacetelescope/roman_datamodels/actions/workflows/ci.yml?query=branch%3Amain

# Run the "Tag and release" workflow

Follow this link:

https://github.com/spacetelescope/roman_datamodels/actions/workflows/release.yml

Click `Run workflow` and enter a description of the release.  This string will be used as the tag message and GitHub release description.  Press the green `Run workflow` button.  This will trigger a sequence of two workflows, first a "Tag and release" and second a "Publish to PyPI".

If either workflow fails, troubleshooting and manual cleanup will be required.

# Confirm new release on PyPI

After the two workflows successfully complete, confirm that the new release appears on PyPI here:

https://pypi.org/project/roman-datamodels/#history

