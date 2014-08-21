This document is a work in progress.  When it is finalized, it should be included as a doc within the repository itself.

### Tag

Tag the release.  In a working copy of the openlayers/ol3 repo:

    # tag the latest from openlayers/master
    git tag -a v3.0.0-beta.3 -m 'v3.0.0-beta.3'

    # push the tag
    git push --tags origin

### Update website

You need a local clone of the openlayers/openlayers.github.io repo, with the `build` branch checked out.

First of all make sure your `build` branch is up-to-dat:
 
    git fetch origin
    git merge --ff-only origin/build

Edit the `src/pages/index.hbs` page to link to the latest release (this will not be a working link until the release page is added below). Commit and push the change:

    # commit the change
    git add src/pages/index.hbs
    git commit -m 'Updating for v3.0.0-beta.3'

    # push to GitHub
    git push origin build

Publish the release artifacts (examples and source) on the website.  In a working copy of the openlayers/openlayers.github.io:

    # update the dependencies
    npm install

    # publish
    treeish=v3.0.0-beta.3 npm run deploy

### Create release page and post archive for download

Create an archive from the artifacts created by the `npm run deploy` step above.  This includes the documentation and source.

    # from your working copy of the openlayers/openlayers.github.io repo
    cd .grunt/openlayers-website/dist/en/
    zip -r v3.0.0-beta.3.zip v3.0.0-beta.3/

Note: we do not rely on the archive created by GitHub because it only contains the source code. Our archive includes the ol builds, the hosted examples, the generated API docs, etc.

Edit the GitHub release page for the tag to include a log of changes since the last release. GitHub release page: https://github.com/openlayers/ol3/releases/new?tag=v3.0.0-beta.3 (do not forget to change the `tag` value in the URL).

Create the change log with: https://github.com/tschaub/github-changelog. For example:

    sudo npm install -g github-changelog
    gh-changelog --merged --owner openlayers --repo ol3 --since 2014-04-07 > changelog.md

Alternative method on Linux:

    git log --merges --abbrev-commit --format=format:'* %s %b - %an' v3.0.0-beta.2..v3.0.0-beta.3 | sed -r 's/Merge pull request (#[0-9]+) from \S* /\1 /' > /tmp/changelog

Alternative method on OSX:

    git log --merges --abbrev-commit --format=format:'* %s %b - %an' v3.0.0-beta.2..v3.0.0-beta.3 | sed -E 's/Merge pull request (#[0-9]+) from \S* /\1 /' > /tmp/changelog

Attach the `.zip` archive created above to the release page.

    