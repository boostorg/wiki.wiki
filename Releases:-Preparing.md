## Download snapshot

In release tools:

    mkdir files-1.66.0.b1.rc1
    cd files-1.66.0.b1.rc1
    ../download_snaphot.sh 1_66_0 _b1_rc1

(The directory is just for local organisation, you can handle it differently)

Often, one of the json files fails to upload. It's possible that the script (`ci_boost_release.py`) can be tweaked to avoid this. So I modified the script a little so that it doesn't die when the json file is missing, but that also means that the tarball's signature hasn't been checked. So I check it's okay and then fake the json file (not very secure!).

For 1.67.0.rc1, I was missing the tar.gz.json file, this is how I handled it:

* Get the sha256 sum from the bintray api at https://api.bintray.com/packages/boostorg/master/snapshot/files
* Check it's the same as the local sum, using 'sha256sum.exe boost_1_67_0_rc1.tar.gz`
* Copy the json file from another file 'cp boost_1_67_0_rc1.tar.bz2.json boost_1_67_0_rc1.tar.gz.json`
* Edit `boost_1_67_0_rc1.tar.gz.json`, changing the sha256 hash, and the filename
* Double check that all the json files are correct (e.g. carefully check that the filename and sha256 values are correct in the output of `sha256sum boost_1_67_0_rc1.* && tail -vn +1 boost_1_67_0_rc1.*.json`).
* For further confirmation, unzip the two files with the same line endings and use `diff -r` to check they're identical (if the json upload failed for both, probably best to rerun the snapshot build in circleci). This can be done as the files are uploading.

This obviously is far from ideal, it would be better to fix the json upload.

## Upload to bintray

* Go to https://bintray.com and sign in.
* Go to https://bintray.com/boostorg/beta/boost or https://bintray.com/boostorg/release/boost
* Click  'New Version'
* Enter something like `1.66.0.beta.1.rc1` or `1.66.0` (we didn't use to create separate versions for release candidates, but I think it's a good idea to, also makes it easy to delete the release candidates later if desired).
* We've been inconsistent in the past in the naming. This makes it harder for people to find stuff.
* We should use "1.78.2.beta1" for the beta releases, and "1.76.0" for the final release names.

For all release candidates or releases:

* Go to version page
* Click 'upload files'
* Upload tarballs + json files - I've occasionally had trouble uploading all files at once, so it might be best to upload the large files separately.
* Enter a path like: `1.66.0.beta.1/source` or `1.66.0/source` (we haven't been using separate paths for release candidates, I worry that it might break something if we change)
* The paths should match the release name.
* Click on 'Save Changes' - note that this can be slow to respond when there are large files, and there's little feedback, but there's usually something you can see on the browser e.g. on Chrome the 'stop' button appears rather the reload button, and at the bottom of the page it says 'Waiting for bintray.com...'.
* Publish files once ready.
* If necessary, also publish binary releases.

Note: files won't appear on download page until they're published.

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