When pushing a new version:

- Ensure `README.md` is up to date (are all the templates listed?).
- Rev the version in `pubspec.yaml`.
- Rev the corresponding version in `lib/src/cli_app.dart`.
- Make sure `CHANGELOG.md` is up-to-date.
- Commit to github.
- Sync locally: `git checkout master; git pull`
- Push to pub (`pub publish`; Devon or Seth can grant permission).
- Create a new GitHub release.
  - Go to https://github.com/google/stagehand/releases.
  - Click **Draft a new release**.
  - Set both the tag version and the release title to v1.X.Y (where 1.X.Y is the new version #).
  - Optionally, describe the release (but we usually don't; that's what the changelog is for).
  - Click **Publish release**.

If you added/removed a template or a template's name changed,
**update the website** (http://stagehand.pub).
We generate the website from the metadata,
using grind to rebuild it and copy it over to the gh-pages branch,
where it's served from:

```
dart tool/grind.dart update-gh-pages
```

Version note: This package has been stable since 0.2.0. The 1.0.0 version is compatible with 0.2.0.
