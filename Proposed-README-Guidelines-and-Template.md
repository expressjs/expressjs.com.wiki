> **NOTE**: This is currently just a proposal per https://github.com/expressjs/discussions/issues/33 for discussion and is not "official."

Every module in expressjs should have a README.md.  The purpose of the README is to:

- Explain the purpose of the module and how to use it.
- Act as a landing page (both on GitHub and npmjs.com) for the module to help people find it via search.  Middleware module READMEs are also incorporated into http://expressjs.com/en/resources/middleware.html.
- Encourage community contributions and participation.

A README should have each section shown in the template, unless it doesn't make sense for that module.  Section headings are styled as `h2`, that is `##` in markdown.

# README Template  

The README title is the module name, styled as an top-level heading, for example 
```
# body-parser
```

**Badges**: At the very top (with no subheading), include any applicable badges, such as npm version/downloads, build status, test coverage, etc. Any badges used should resolve properly (i.e. not display a broken image).

Possible badges include:
- npm version: `[![NPM Version][npm-image]][npm-url]`
- npm downloads: `[![NPM Downloads][downloads-image]][downloads-url]`
- Build status: `[![Build Status][travis-image]][travis-url]`
- Test coverage: `[![Test Coverage][coveralls-image]][coveralls-url]`
- Tips: `[![Gratipay][gratipay-image]][gratipay-url]`

> For discussion: Do we want to make any badges required?  Or should all be optional?

**Summary**: Following badges, provide a one- or two-sentence description of what the module does.  This should be the same as the npmjs.org blurb (which comes from the description property of `package.json`).  Since npm doesn't handle markdown for the blurb, avoid using markdown in the summary sentence.

**TOC** (Optional): For longer READMEs, provide a table of contents that has a relative link to each section.

## Overview

Optionally, include a `##Overview` section of one or two paragraphs with more high-level information on what the module does, what problems it solves, why one would use it and how.  Don't just repeat what's in the summary.

## Installation

Required.  Titled `##Installation`, this section is typically just:

```sh
$ npm install module-name
```

But include any other steps or requirements. 

NOTE: Use the `sh` code block to make the shell command display properly on the website. 
 
## Basic use

> For discussion: I personally prefer "use" over "usage", but that's just my pet peeve ;-)

- Provide a general description of how to use the module with code sample.  Include any important caveats or restrictions.
- Explain the most common use cases.

## Examples

Every README should have at least one example; ideally more.  For code samples, be sure to use the `js` code block, for proper display in the website, e.g.: 

```js
var csurf = require('csurf')
...
```

## API 

> For discussion: Should this come before or after "Examples"?  Most expressjs READMES currently have it first, but it's common to want to see example code first.

Provide complete API documentation.  Every function should have its own third-level (`###`) sub-heading.

> For discussion: This formatting spec is pretty detailed so the API doc will match the Express API docs.  Is that appropriate?

Formatting conventions:

```
### Function_name(arg, options [, optional_arg]  ... )
```

**Options objects**

For arguments that are objects (for example, options object), describe the properties in a table, as follows.
This matches the formatting used in the [Express API docs](http://expressjs.com/en/4x/api.html).

|Property | Description | Type | Default|
|----------|-----------|------------|-------------|
|Name of the property in `monospace`. | Brief description | String, Number, Boolean, etc. | If applicable.|

If all the properties are required (i.e. there are no defaults), then you can omit the default column.

Instead of very lengthy descriptions, link out to subsequent paragraphs for more detailed explanation of specific cases (e.g. "When this property is set to 'foobar', xyz happens; see <link to section below>.)

If there are options properties that are themselves options, use additional tables.  See http://expressjs.com/en/4x/api.html#app.settings.table `trust proxy` and `etag` properties.

> For discussion: Most of the READMEs currently use "sub-sub-sections" for each options property, so if we adopt this, it will require some reformatting (for which I'm happy to open PRs--CRM).

## Tests

> For discussion: Do we want to require or suggest this section?

What tests are included; how to run them. The convention for running tests is `npm test`.  All our projects should follow this convention.

## Contributors

Names of module "owners" (lead developers) and other developers who have contributed.

> Most current READMEs don't have this.  Is it appropriate?

## License

Link to the license, with a short description of what it is, e.g. "MIT" or whatever.  Ideally, avoid putting the license text directly in the README; link to it instead.
