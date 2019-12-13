When pushing a new version:

- Ensure [README.md](https://github.com/dart-lang/stagehand/blob/master/README.md) is up to date (are all the templates listed?).
- Rev the version in [pubspec.yaml](https://github.com/dart-lang/stagehand/blob/master/pubspec.yaml).
- Make sure [CHANGELOG.md](https://github.com/dart-lang/stagehand/blob/master/CHANGELOG.md) is up-to-date.
- Commit to GitHub.
- Sync locally: `git checkout master; git pull`
- Push to pub (`pub publish`; Devon, Seth, or Kathy can grant permission).
- Create a new GitHub release.
  - Go to https://github.com/dart-lang/stagehand/releases.
  - Click **Draft a new release**.
  - Set both the tag version and the release title to v3.X.Y (where 3.X.Y is the new version #).
  - Describe the release (just copy from [CHANGELOG.md](https://raw.githubusercontent.com/dart-lang/stagehand/master/CHANGELOG.md)).
  - Click **Publish release**.

**Version note:** This package has been stable since 0.2.0. The 1.0.0 version is compatible with 0.2.0.

## Notify authors

If any templates, template names, or template descriptions have changed, notify the authors of
[pages that depend on templates](https://github.com/dart-lang/stagehand/wiki/Docs-that-depend-on-stagehand).