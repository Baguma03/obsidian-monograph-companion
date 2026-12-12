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
4. Create an annotated tag named after the version. Its message becomes the
   release notes, so write a title line followed by a list of changes. Then
   push the tag:

   ```sh
   git tag -a 1.2.2 -m "Monograph Companion 1.2.2" -m "- What changed."
   git push origin 1.2.2
   ```

The `release` workflow (`.github/workflows/release.yml`) then checks that the
tag matches `manifest.json`, signs `main.js`, `manifest.json` and `styles.css`
with GitHub build provenance attestations, and publishes a release with those
files attached and the tag message as its notes. A tag that does not match the
manifest, or has no message, fails the workflow and creates no release.
