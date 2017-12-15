## Download snapshot

In release tools:

    mkdir files
    cd files
    ../download_snaphot.sh 1_66_0 _b1_rc1

Fake up json files if necessary

## Upload to bintray

When creating the first release candidate:

* Go to https://bintray.com and sign in.
* Go to https://bintray.com/boostorg/beta/boost or https://bintray.com/boostorg/release/boost
* Click  'New Version'
* Enter something like `1.66.0.beta.1` or `1.66.0`

For all release candidates or releases:

* Go to version page
* Click 'upload files'
* Upload tarballs + json files - possibly only one big file at a time, I had trouble uploading all at once.
* Use path like: `1.66.0.beta.1/source` or `1.66.0/source`
* Publish files once ready.
* If necessary, also publish binary releases.

Note: files won't appear on download page until they're published.

## Update server

ssh into server

    cd boost-tasks
    ./release-from-bintray 1.66.0.beta1.rc1
    cd var/data/repos/website
    git diff

'release-from-bintray' should have installed the documentation for the website and updated the repo.
Check git output, add new release notes if appropriate, commit and push - this will update the website.

If necessary, manually edit `generated/state/release.txt` in website repo to add link to windows binary download, and run `site-tools/update-pages.php` to regenerate pages with link:

* Look for record starting with something like `(boost-1.66.0 beta1` or `(boost-1.66.0`.
* If not present, add to end of record:
    -third_party.windows.title
    "Windows Binaries
    -third_party.windows.url
    "https://dl.bintray.com/boostorg/beta/1.nn.n/binaries/
  See other records for examples.

TODO: `release-from-bintray` expected the release candidate to be in the beta page, but I've been doing it in the release page. To get it to work I used: `./release-from-bintray 1.66.0.rc1 https://bintray.com/boostorg/release/boost/1.66.0`. Maybe `release-from-bintray` should just check multiple locations?

TODO: Very minor bug, when releasing a library, a historical entry is left for the beta, as it has a different value for `boost-version`. Works fine though.

## For beta/full release - set as released on website

Don't do this for release candidates.
After checking that the documentation is on the website, run 'site-tools/set-release-status.php 1.66.0.beta1'

## Email mailing list

Templates at the [release communications](https://github.com/boostorg/boost/wiki/Release-Communications) page.