# Contributing to Monograph Companion

## Development

`main.js` is plain CommonJS with no build step; Obsidian loads it as it is. Its
DOM-independent helpers (`makeLabels`, `dropNested`, `continuesLink`) are
exported as `module.exports.__test` so they can be tested outside Obsidian.

## Releasing

Obsidian installs a plugin from the GitHub release whose tag equals the
`version` in `manifest.json`, so tags are the bare version number, without a
`v` prefix.

1. Set the new version in `manifest.json`, and raise `minAppVersion` if the
   release uses newer Obsidian APIs.
2. Add the same version to `versions.json`, mapped to that `minAppVersion`.
3. Commit both files.
4. Tag the commit with the version and push the tag:

   ```sh
   git tag 1.2.1
   git push origin 1.2.1
   ```

The `release` workflow (`.github/workflows/release.yml`) then checks that the
tag matches `manifest.json` and publishes a release with `main.js`,
`manifest.json` and `styles.css` attached. A tag that does not match fails the
workflow and creates no release.
