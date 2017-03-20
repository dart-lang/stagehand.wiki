This page is aimed at owners of this repo. It gives the streamlined process for making and releasing a very simple, safe change to an existing template. See [PR 319](https://github.com/google/stagehand/pull/319) for typical diffs for such a change.

1. Update your repo, and create a branch for your change:

   ```
   git pull
   git checkout -b angular-b15
   ```

1. `pub update`

1. Go to the template's directory, and make the change:

   ```
   cd templates/web-angular/
   vim pubspec.yaml
   ```

1. Check which pages might be affected by your change,
and notify the authors. See [Docs that depend on stagehand](/google/stagehand/wiki/Docs-that-depend-on-stagehand).

1. From the root directory of your stagehand repo, compress your template into the generator:

   ```
   cd ../..
   dart tool/grind.dart build
   ```

1. Test your change:

   ```
   pub global deactivate stagehand
   pub global activate --source path `pwd`
   mkdir ~/tmp/test-b15
   cd ~/tmp/test-b15
   stagehand web-angular
   pub get
   pub serve
   (open http://localhost:8080 in a browser) 
   ```

1. Edit CHANGELOG.md to add this change.
   * Check [issues](https://github.com/google/stagehand/issues) and
     [pull requests](https://github.com/google/stagehand/pulls)
     to see whether other changes need to go into this release.

   * If this is the only change in this release, add a new section for this change,
     `## 1.0.x`, where the last release's version # was 1.0.(x-1).

     ```
   ## 1.0.6
   - Updated `web-angular` to `2.0.0-beta.15`.
   ```

   * If this is the first change in this release but you might have other commits,
     then instead of a version number use `## Unreleased`.

1. If this is the only/last change in this release, update the version # in two places:
   * `pubspec.yaml` (in the root of your stagehand repo)
   * `lib/src/cli_app.dart`

1. Commit your changes, and push them to GitHub. Wait for tests to pass...

1. Merge your PR on GitHub.

1. Sync locally, and delete your merged branch:

   ```
   git checkout master; git pull; git branch -d angular-b15
   ```

1. Push to pub:

   ```
   pub publish
   ```

1. Create a new GitHub release (these directions are copied from
   [Pushing a new version](https://github.com/google/stagehand/wiki/Pushing-a-new-version)):

   1. Go to https://github.com/google/stagehand/releases.
   1. Click **Draft a new release**.
   1. Set both the tag version and the release title to v1.X.Y (where 1.X.Y is the new version #).
   1. Click **Publish release**.

1. Reset stagehand:

   ```
   pub global deactivate stagehand
   pub global activate stagehand
   ```

You're done!