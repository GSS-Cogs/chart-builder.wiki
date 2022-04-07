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

The early versions of the `volto-chart-builder` extension used `mrs-developer` to directly include `chart-builder`.  

When doing this, `chart-builder` gets included as a [yarn workspace](https://classic.yarnpkg.com/en/docs/cli/workspace), which  means dependencies for `chart-builder` are included in `volto-chart-builder` (and in `dd-cms`, because we developed the extension inside that project). There is a webpack major version number conflict between `react-scripts` in `chart-builder` (v5) and `dd-cms` (v4). To resolve this initially, we used a branch in `chart-builder` that had the react-scripts dependency removed.

This allowed rapid iteration in the stand alone chart builder, which could then be easily pulled into the `volto-chart-builder` extension, using a `git` branch via `mrs-developer`.  

Long term, `volto-chart-builder` should be using the packaged `chart-builder`. This will introduce some development friction; in principle creating lots of dev point releases in npm for `chart-builder`. This is no good, so the solution is to use [yarn  link](https://classic.yarnpkg.com/lang/en/docs/cli/link/) and a watching `webpack` config that repeatedly builds the packaged version, without publishing it to npm.

The steps to make this all work are, starting from scratch

```shell
# clone chart-builder
git clone git@github.com:GSS-Cogs/chart-builder.git
cd chart-builder
# install the deps
yarn install
# start the packaged dev watch
yarn library-dev
# in a separate shell, from the chart-builder dir, setup the yarn link
cd dist
# this should register the "gss-cogs-chart-builder" link
yarn link
```

In your project that plans to use chart-builder:

```shell
cd project-using-chart-builder
yarn link gss-cogs-chart-builder
# > yarn link v1.19.1
# > success Using linked package for "gss-cogs-chart-builder".

# don't forget to include it as a first party dependency too;
# devs will eventually want to just pull the packaged version
yarn add gss-cogs-chart-builder
```

The `chart-builder/dist` files will be replaced whenever you edit the chart-builder sources. Your `project-using-chart-builder` now effectively uses your local dev copy of `chart-builder`

Eventually you'll build and release a formal version of chart-builder:

```
cd chart-builder
VERSION=x.y.z yarn library
cd dist ; npm publish
```

And you will pin the project using chart builder:

```
cd project-using-chart-builder
yarn add gss-cogs-chart-builder@x.y.z
```


