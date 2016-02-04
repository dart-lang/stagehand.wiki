When pushing a new version:

- Ensure README is up to date (are all the templates listed?)
- rev the version in the pubspec.yaml file
- rev the corresponding version in lib/src/cli_app.dart
- make sure the changelog.md file is up-to-date
- commit
- create a new github release (https://github.com/google/stagehand/releases)
- push to pub (Devon or Seth can grant permission).
- possibly, rev the version to the next highest number, with the `-dev` suffix

If you added/removed a template or a template's name changed,
**update the website** (http://stagehand.pub).
We generate the website from the metadata,
using grind to rebuild it and copy it over to the gh-pages branch,
where its served from:
`grind update-gh-pages`.