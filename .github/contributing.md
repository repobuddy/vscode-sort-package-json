# Contributing

## Releasing and publishing

A change that users would notice needs a changeset: run `pnpm cs`, and commit
the file it writes under `.changeset/`.

Merging to `main` runs [`release`](workflows/release.yml). While changesets are
pending it opens or updates the "Version Packages" pull request and releases
nothing. Merging that pull request sets the version, writes the changelog, tags,
and makes the GitHub release with the `.vsix` attached. The package is private,
so nothing goes to npm.

`release` then starts [`publish-vscode`](workflows/publish-vscode.yml) for the
new tag. That run builds one `.vsix` from the tag and waits for a reviewer of the
`publish-vscode` environment. Approving it publishes to the VS Code Marketplace
and to Open VSX. A run that is not approved within 30 days fails.

To publish a tag again, or one whose run did not finish:

```sh
gh workflow run publish-vscode.yml -f tag=v1.2.3
```

A registry that already holds the version is passed over.

The publisher `unional` is part of the extension's permanent id,
`unional.vscode-sort-package-json`, so do not change it.

Do these once, in order, before the first publish. Create the environment before
anything starts the workflow: GitHub creates a missing environment with no
protection.

### Once, on GitHub

In the repository's settings:

1. Under **Actions**, then **General**, turn on **Allow GitHub Actions to create
   and approve pull requests**. Without it `release` cannot open the "Version
   Packages" pull request.
2. Create the environment `publish-vscode`. Allow only `main` to deploy to it,
   and add required reviewers
   ([Open VSX recommends an environment and reviewers][ovsx-blog]).

### Once, on the VS Code Marketplace

[Publishing extensions][vsce-docs]:

1. At <https://marketplace.visualstudio.com/manage>, open the publisher
   `unional`.
2. Choose **Trusted Publishing**, then **Create**.
3. Enter repository owner `repobuddy`, repository `vscode-sort-package-json`,
   workflow `publish-vscode.yml`, and environment `publish-vscode`.

### Once, on Open VSX

[Trusted Publishing][ovsx-trusted]:

1. Sign in to <https://open-vsx.org> as an owner of the namespace `unional`.
2. Under **Settings**, then **Trusted Publishers**, pick the namespace and the
   extension `vscode-sort-package-json`, and enter owner `repobuddy`, repository
   `vscode-sort-package-json`, workflow `publish-vscode.yml`, and environment
   `publish-vscode`.

### After both registries have published

Delete what only the old publishing used: the `VSCE_PAT` and `OPEN_VSX_TOKEN`
secrets, once no other repository uses them, and the tokens behind them.

No workflow uses `CI_GITHUB_TOKEN` or `NPM_TOKEN`.

[vsce-docs]: https://code.visualstudio.com/api/working-with-extensions/publishing-extension
[ovsx-blog]: https://blogs.eclipse.org/post/tamas-cservenak/trusted-publishing-open-vsx
[ovsx-trusted]: https://github.com/eclipse-openvsx/openvsx/wiki/Trusted-Publishing
