# Publishing the extension

The extension is configured for the Visual Studio Marketplace publisher
`ymknr1582`.

## One-time Marketplace setup

1. Create or verify the publisher `ymknr1582` at the
   [Visual Studio Marketplace publisher management page](https://marketplace.visualstudio.com/manage).
2. Open the publisher's **Trusted Publishing** settings and create a policy:

   | Field | Value |
   | --- | --- |
   | Policy name | GitHub release workflow |
   | Repository owner | `akrym1582` |
   | Repository | `Git-Topology-Viewer` |
   | Workflow | `publish-extension.yml` |
   | Environment | Leave empty |

3. No PAT or GitHub Actions secret is required. The workflow requests a short-lived
   OIDC credential with `id-token: write` and publishes using `vsce publish --oidc`.

See the [VS Code publishing documentation](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#secure-automated-publishing-to-visual-studio-marketplace).

The publisher ID in `package.json` must match the Marketplace publisher exactly.
The GitHub repository owner may be different from the Marketplace publisher ID.

The PNG icon is generated from `resources/topology.svg`. If the SVG changes,
regenerate the Marketplace icon with:

```powershell
npm run icon:generate
```

This command uses the pinned Playwright browser dependency. If Chromium is not
installed in the environment yet, run `npm run smoke:install` once first.

## Validate and package locally

```powershell
npm ci
npm run typecheck
npm test
npm run package:check
npm run package
```

`package:check` lists the files that will be included. `package` builds the
extension and creates a `.vsix` file in the repository root. The PNG icon is
`resources/topology.png` and is referenced by `package.json`.

## Publish from GitHub Actions

Run **Actions → Publish VS Code extension** from the `main` branch and select a
semantic-version bump. Leave `retry_tag` empty.
Leave **Publish the extension to the Visual Studio Marketplace** disabled for a
package-only release, or enable it after configuring Trusted Publishing.
The workflow validates, builds, packages, commits and tags the version bump,
optionally publishes to the Marketplace, and creates a GitHub release.

### Retry an existing version

If publishing fails after the version commit and tag were pushed, start a new
workflow run on `main` with `retry_tag` set to the existing tag (for example,
`v0.4.7`). Set `publish_marketplace` to true to retry Marketplace publishing.
The version bump selection is ignored when a retry tag is supplied.

The workflow checks that the tag is a version tag reachable from main and that
its version matches the package manifest. It then rebuilds from the tagged
commit without bumping the version, committing or pushing a tag. A Marketplace
version that already exists is skipped, and any existing GitHub release is
left unchanged. Do not use GitHub's **Re-run jobs** on a failed old workflow:
start a new run with the retry tag so the updated workflow is used.
