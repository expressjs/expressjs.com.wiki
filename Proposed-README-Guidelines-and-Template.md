> **NOTE**: This is currently just a proposal per https://github.com/expressjs/discussions/issues/33 for discussion and is not "official."

## README Guidelines

Every module in expressjs should have a README.md.  

The purpose of the README is to:

- Explain the purpose of the module and how to use it.
- Act as a landing page (both on GitHub and npmjs.com) for the module to help people find it via search.  Middleware module READMEs are also incorporated into http://expressjs.com/en/resources/middleware.html.
- Encourage community contributions and participation.

### Sections

The README should have the following sections:

- **Badges**: At the very top, include any applicable badges, such as npm version/downloads, build status, test coverage, etc.
- **Summary**: A one-sentence description of what the module does.  This should be the same as the npmjs.org blurb (which comes from the description property of `package.json`).  Since npm doesn't handle markdown for the blurb, avoid using markdown in the summary sentence.
- **Overview**: A paragraph with more high-level information on what the module does, what problems it solves, why one would use it and how, etc.    
- **Installation**:  Typically this is just
      `npm install module-name`
    But include any other steps or requirements.  
- **Basic use**:  
 - Start with a very simple example in the README, then link to further examples in the `/examples` directory, if provided.  
 - Briefly explain the most common use cases.
- **Related resources** (optional): Link to other docs, relevant blog posts, other relevant modules.
- **Tests**: What tests are included; how to run them. The convention for running tests is `npm test`.  All our projects should follow this convention.
- **Contributors**: Names of module "owners" (lead developers) and other developers who have contributed.
- **License** - Link to the license, with a short description of what it is, e.g. "MIT" or whatever.

## README Template

### Badges

Possible badges include:
- npm version: `[![NPM Version][npm-image]][npm-url]`
- npm downloads: `[![NPM Downloads][downloads-image]][downloads-url]`
- Build status: `[![Build Status][travis-image]][travis-url]`
- Test coverage: `[![Test Coverage][coveralls-image]][coveralls-url]`
- Tips: `[![Gratipay][gratipay-image]][gratipay-url]`

