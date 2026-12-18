Buildpack for Node.js, io.js And Meteor
=======================================

This is the official [Scalingo buildpack][buildpack] for Node.js apps.

> This is the Heroku Classic Buildpack for Node.js. If you are instead looking for the Heroku Cloud Native Buildpack for Node.js, you may find it [here](https://github.com/heroku/buildpacks-nodejs).

## Getting Started

See the [Getting Started with Node.js on Scalingo][doc] tutorial.


## Application Requirements

A `package.json` file must be present in the root (top-level) directory of your
app's source code.

The buildpack supports the npm, Yarn, and pnpm package managers, selected by
the lockfile present in your app:
- `package-lock.json` (npm)
- `yarn.lock` (Yarn)
- `pnpm-lock.yaml` (pnpm)

If no lockfile is found, npm is used. A lockfile is strongly recommended for
reproducible builds.


## Configuration

### Node.js Version

Specify the Node.js version for your app with the `engines.node` field in
`package.json`:

```json
{
  "engines": {
    "node": "26.x"
  }
}
```

We recommend using a major version range (like `26.x`) rather than pinning an
exact version, so your app automatically receives Node.js security and bug-fix
updates.

If you don't specify a version, the buildpack uses the current recommended LTS
release.

For the list of supported Node.js versions, see [our documentation][versions].

## Documentation

For more information about using Node.js on Scalingo, see
[our documentation][doc].


[buildpack]: https://doc.scalingo.com/platform/deployment/buildpacks/intro
[doc]: https://doc.scalingo.com/languages/nodejs/start
[versions]: https://doc.scalingo.com/languages/nodejs/start#availability
