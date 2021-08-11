## Build releases and upload to Artifactory

In release tools:

    mkdir files-1.78.0
    cd files-1.78.0
    ../release-tools/publish_release.py 1_78_0

(The directory is just for local organization, you can handle it differently)

[ _Note: `publish_release.py` uses the JFrog command-line tool. You'll need to install it and configure it. See the text at the top of `publish_release.py`_ ]

The `publish_release.py` has options for other kinds of releases:

    ../release-tools/publish_release.py 1_78_0 -r 1        # --> 1_78_0_rc1 (release candidate 1)
    ../release-tools/publish_release.py 1_78_0 -b 23       # --> 1_78_0_b23 (beta 23)
    ../release-tools/publish_release.py 1_78_0 -b 23 -r 34 # --> 1_78_0_b23_rc34 (beta 23 candidate 34)

This script downloads the snapshots, creates the JSON artifacts, and uploads them to Artifactory.

## Update server

Verify that the release notes are correct before proceeding with this step.
* The `[purpose]` section should have the New Libraries and Updated Libraries specified.
* The `[section Compilers Tested]` section should have the compiler versions listed.

ssh into server

    cd boost-tasks
    ./release-from-bintray 1.66.0.beta1.rc1
    cd var/data/repos/website
    git diff

Sometimes this fails with the exception `Unable to find file to download`, this means that the file isn't in the location the script expects (e.g. the script checks in beta for the release candidates, but we usually put them in beta). Can pass the URL to web interface in the second parameter, e.g. `./release-from-bintray 1.67.0.rc1 https://bintray.com/boostorg/release/boost/1.67.0.rc1`. The logic for finding the correct directory is in `boost-tasks/src/BoostTasks/BinTrayCache.php`, in the function `fetchDetails`.

'release-from-bintray' should have installed the documentation for the website and updated the repo.
Check git output, add new release notes if appropriate, commit and push - this will update the website.

If necessary, manually edit `generated/state/release.txt` in website repo to add link to windows binary download, and run `site-tools/update-pages.php` to regenerate pages with link. Look for record starting with something like `(boost-1.66.0 beta1` or `(boost-1.66.0`, and to the end of the record:

    -third_party.windows.title
    "Windows Binaries
    -third_party.windows.url
    "https://dl.bintray.com/boostorg/beta/1.nn.n/binaries/

TODO: `release-from-bintray` expected the release candidate to be in the beta page, but I've been doing it in the release page. To get it to work I used: `./release-from-bintray 1.66.0.rc1 https://bintray.com/boostorg/release/boost/1.66.0`. Maybe `release-from-bintray` should just check multiple locations?

TODO: Very minor bug, when releasing a library, a historical entry is left for the beta, as it has a different value for `boost-version`. Works fine though.

## For beta/full release - set as released on website
Don't do this for release candidates.

Tag the release in git. Make sure the correct versions of the super project and submodules are checked out, and then do something like:

    git tag boost-1.68.0
    git submodule foreach 'git tag boost-1.68.0'
    git push origin boost-1.68.0
    git submodule foreach 'git push origin boost-1.68.0'

After checking that the documentation is on the website, run `site-tools/set-release-status.php 1.66.0.beta1`

## Email mailing list

Templates at the [release communications](https://github.com/boostorg/wiki/wiki/Releases%3A-Communications) page.