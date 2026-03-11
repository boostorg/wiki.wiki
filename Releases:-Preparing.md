## Disable the CI bot that merges changes into the super project.

On the ["Actions secrets and variables" page for the superproject](https://github.com/boostorg/boost/settings/variables/actions), create a new repository variable named "BLOCK_MASTER". Give it a value (the value doesn't matter - I use 'yes')

## Build releases and upload to `archives.boost.io

ssh to `admin-server.boost.cpp.al`.

    mkdir 1.91.0
    cd 1.91.0
    ../release-tools/publish_release.py 1.91.0

(The directory is just for local organization, you can name it whatever you want)

The `publish_release.py` has options for other kinds of releases:

    ../release-tools/publish_release.py 1_78_0 -r 1        # --> 1_78_0_rc1 (release candidate 1)
    ../release-tools/publish_release.py 1_78_0 -b 23 -g    # --> 1_78_0_b23 (beta 23) and tags the release
    ../release-tools/publish_release.py 1_78_0 -b 23 -r 34 # --> 1_78_0_b23_rc34 (beta 23 candidate 34)

This script downloads the snapshots, creates the JSON artifacts, (optionally) tags the release in GitHub, and uploads them to `archives.boost.io`.  Note: We do not tag release candidates, only beta and final releases.

## For beta/full release - set as released on website
Don't do this for release candidates.

Tag the release in git. 
_[ Update August 2025: The tagging is now done by the `publish_release.py` script if you pass `--git-tag` or `-g`]_
Make sure the correct versions of the super project and submodules are checked out:

    git submodule update --init --recursive --checkout

Then do something like:

    git tag boost-1.78.0
    git submodule foreach 'git tag boost-1.78.0'
    git push origin boost-1.78.0
    git submodule foreach 'git push origin boost-1.78.0'

After checking that the documentation is on the website, run `site-tools/set-release-status.php 1.78.0` [_Is this still necessary?_]

## Updating the windows binaries

Tom Kent stages the windows binaries.  They need to be copied into place.  `publish_release.py` does this now_

    jfrog rt cp --flat=true main/staging/1.78.0/binaries/\* main/release/1.78.0/binaries/

## Email mailing list

Templates at the [release communications](https://github.com/boostorg/wiki/wiki/Releases%3A-Communications) page.