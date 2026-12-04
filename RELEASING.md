# Release process

- update version in `package.json`
- commit with `Release <version>` in commit message
- on push to `main`, the `npm-publish` workflow publishes to npm if that
  version is not published yet, then adds the `v<version>` tag

## Authentication

Publishing uses [npm trusted publishing](https://docs.npmjs.com/trusted-publishers)
(OIDC): no npm token is stored in the repo. The package's trusted publisher on
npmjs.com must point to `Tiliavir/mvw-search-index`, workflow `npm-publish.yml`.
Renaming the workflow file or the repo breaks publishing until that setting is
updated.
