# Overview 

Chart builder is developed using the `react-scripts` package as a stand alone "app".

This allows a rapid development and test cycle directly on chart builder itself.

It is designed to be usable as a library in third party projects that need a chart building element. It is published to NPM as the [gss-cogs-chart-builder](https://www.npmjs.com/package/gss-cogs-chart-builder) package for this purpose.

We have a volto extension called "volto-chart-builder" that uses the chart builder as a library.

# Packaging

We use the webpack included with `react-scripts` to create the package. 

There is a separate entry point for the packaged version in [src/library.js](https://github.com/GSS-Cogs/chart-builder/blob/main/src/library.js), that only exposes the React components and extras needed to embed chart builder.

The [webpack.library.config.js](https://github.com/GSS-Cogs/chart-builder/blob/main/webpack.library.config.js) contains the webpack config used to produce the package.

## Rapid Iteration with packaged chart-builder

`volto-chart-builder` extension uses `mrs-developer` to directly include `chart-builder`.  

When doing this, `chart-builder` gets included as a [yarn workspace](https://classic.yarnpkg.com/en/docs/cli/workspace), which  means dependencies for `chart-builder` are included in `volto-chart-builder` (and in `dd-cms`, because we developed the extension inside that project). There is a webpack major version number conflict between `react-scripts` in `chart-builder` (v5) and `dd-cms` (v4). 

To resolve this, we maintain a separate `library` branch that has the `react-scripts` dep removed,
but which keeps having `main` merged into it.

We still use `mrs-developer` in `dd-cms` but have some custom webpack config so it "looks" like we
are using an npm packaged version.

# Releasing a new version to npm

Build and release a formal version of chart-builder:

```
cd chart-builder
VERSION=x.y.z yarn library
cd dist ; npm publish
```

