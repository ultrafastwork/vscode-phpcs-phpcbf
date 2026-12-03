# vscode-phpcbf

![Current Version](https://img.shields.io/open-vsx/v/ultrafastwork/vscode-phpcs-phpcbf?label=version)
![Open VSX Registry Installs](https://img.shields.io/open-vsx/dt/ultrafastwork/vscode-phpcs-phpcbf?label=VSX%20Installs)
![GitHub issues](https://img.shields.io/github/issues-raw/ultrafastwork/vscode-phpcs-phpcbf)

Integrates [phpcs & phpcbf](https://github.com/squizlabs/PHP_CodeSniffer.git) into [Visual Studio Code (VS Code)](https://code.visualstudio.com/).

This extension is designed to use an auto config search functionality. When it finds a configuration file through auto search this extension should use that configuration file to create reports with phpcs and apply fixes with phpcbf based on the same configuration.

## Setup Development Version

- Install [pnpm](https://pnpm.io/installation) (the version pinned in `packageManager` in `package.json`, e.g. via `corepack enable`). npm and yarn are not supported.
- Install the VS Code [Biome extension](https://marketplace.visualstudio.com/items?itemName=biomejs.biome) (for linting and formatting code)
- Install the VS Code [markdownlint extension](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint) (for linting Markdown files)
- Clone this repository and checkout the `main` branch
- Open the cloned repository folder using VS Code
- Install the dependencies using `pnpm install`

## Run/Debug Development Version

To run the development version of the `vscode-phpcs-phpcbf` extension:

- Open the cloned repository folder using VS Code
- Select sidebar option `Debug`
- Press `Start Debugging` button or hit <kbd>F5</kbd>

This will launch a new VS Code window named `Extension Development Host`, automatically using the development version of the `vscode-phpcs-phpcbf` extension.

## Installing the Development Version

To install a development version of this extension for testing you will need to package the project into a `.vsix` file.

- In the root of the project run: `pnpm run package` (runs `vsce package --no-dependencies` via `pnpm dlx`; the extension is bundled with esbuild, so `node_modules` is not shipped)
- From the VSCode main menu, select "Extensions", click the `...` on the Extensions tab.
- Find the option that is `Install from VSIX...` and follow the prompts.
- After installing, you may need to reload VSCode.

## Publishing Releases

Using the Release system on Github, draft a new release with the desired version tag. The github workflow should handle updating the package.json version and the changelog. It will then publish the release to both VS Marketplace and the Open VSX Registry. Pre-releases are not published.

Both registries are published from the `production` GitHub environment:

- **VS Marketplace** uses [Trusted Publishing](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#publish-with-github-actions-and-trusted-publishing), so no token is stored. The publisher needs a policy for owner `ultrafastwork`, repository `vscode-phpcs-phpcbf`, workflow `publish.yml` and environment `production`.
- **Open VSX Registry** uses an access token stored as the `OPEN_VSX_TOKEN` environment secret. Replace the secret if the token is revoked or rotated.

If Open VSX succeeds but the VS Marketplace fails, run the `Deploy Extension` workflow manually with `skip_open_vsx` enabled.
