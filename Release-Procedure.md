This document is a work in progress.  When it is finalized, it should be included as a doc within the repository itself.

### Create a release branch

The release process involves a couple changes to the repository: updating the version number in package.json and adding a changelog.  In order to make these release-related changes, create a branch in your ol3 clone.  Note that all the examples below use 3.1.0 as the release version (and 3.0.0 as the previous release).  You'll want to use the appropriate version numbers for the release you're working toward.

    git checkout -b release-v3.1.0 master

### Create a changelog

Create a changelog for all merges to master since the previous release (see the note below about a potential [race condition](#race-condition) here).  You'll want to create a log for all changes since the previous release and name the resulting file like the target release.

    ./tasks/changelog.sh v3.0.0.. >> changelog/v3.1.0.md

Edit the resulting changelog file with any summary notes or special upgrade considerations.

You can extract the upgrade considerations from the [`changelog/upgrade-notes.md`](https://github.com/openlayers/ol3/blob/master/changelog/upgrade-notes.md) file, by looking at the upgrade notes that are not yet assigned to a specific version.

Now edit the [`changelog/upgrade-notes.md`](https://github.com/openlayers/ol3/blob/master/changelog/upgrade-notes.md) to add a new section at head of the file, `### v3.1.0` for example.

Commit your changes:

    git add changelog/v3.1.0.md
    git add changelog/upgrade-notes.md
    git commit -m 'Changelog for v3.1.0'

### Update `package.json`

Update the version number in `package.json` to reflect the target release.  Create a commit for this change as well.

E.g.
```json
{
  "name": "openlayers",
  "version": "3.1.0"
}
```

    git add package.json
    git commit -m 'Update package version to 3.1.0'

### Merge the release branch

Create a pull request and merge the release branch.  This allows for any final review of upgrade notes or other parts of the changelog.

### Tag

Tag the release.  In a working copy of the openlayers/ol3 repo:

    # tag the latest from openlayers/master
    git tag -a v3.1.0 -m '3.1.0'

    # push the tag
    git push --tags openlayers

### Publish to npm

Run the `publish.sh` task with the version number as specified in the `package.json` (without the "v" prefix).  The `publish.sh` script makes sure that the tag name and the version in `package.json` for that tag match. This implies you have an npm user account which has the correct permissions.

    ./tasks/publish.sh 3.1.0

### Update website

It is advisable to wait with this step until the cdnjs url is available (e.g. https://cdnjs.cloudflare.com/ajax/libs/ol3/3.1.0/ol.js for 3.1.0). This can take up to 24 hours.

You need a local clone of the openlayers/openlayers.github.io repo, with the `build` branch checked out.

First of all make sure your `build` branch is up to date.  Note that the deploy step requires that the remote is named `origin`.
 
    git fetch origin
    git merge --ff-only origin/build

Edit the `package.json` page to include the version number for the latest release (e.g. `"version": "3.1.0"`). Commit and push the change:

    # commit the change
    git add package.json
    git commit -m 'Updating for v3.1.0'

    # push to GitHub
    git push origin build

Publish the release artifacts (examples and source) on the website.  In a working copy of the openlayers/openlayers.github.io:

    # update the dependencies
    npm install

    # publish
    treeish=v3.1.0 npm run deploy

### Create release page and post archive for download

Create an archive from the artifacts created by the `npm run deploy` step above.  This includes the documentation and source.

    # from your working copy of the openlayers/openlayers.github.io repo
    cd .grunt/openlayers-website/dist/en/
    zip -r v3.1.0.zip v3.1.0/

    # + small dist (library+css only) package
    mkdir v3.1.0-dist
    cp v3.1.0/build/ol.js v3.1.0/build/ol-debug.js v3.1.0/css/ol.css v3.1.0-dist
    zip -r v3.1.0-dist.zip v3.1.0-dist/

Note: we do not rely on the archive created by GitHub because it only contains the source code. Our archive includes the ol builds, the hosted examples, the generated API docs, etc.

Edit the GitHub release page for the tag to include the Markdown from the changelog created above.

Attach the `.zip` archive created above to the release page.

### Github issues

Move all open issues that are in the current milestone to the next one if needed. Close out the milestone and create a milestone for the next release.

### Notes

<a name="race-condition"></a>
Note that there is a potential race condition related to creating a changelog before a release is tagged.  This could be avoided by generating the changelog after tagging the release.  However, since we already need to make a change to the repository for the release (updating the version in package.json), the changelog creation step is included with this change for convenience.  There aren't serious consequences associated with missing an entry in the changelog, so this should be an acceptable tradeoff.