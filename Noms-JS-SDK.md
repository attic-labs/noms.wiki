The Noms JS SDK is published as an [npm module](https://docs.npmjs.com/getting-started/what-is-npm). At this point we only have a [private module](https://docs.npmjs.com/private-modules/intro) but the intention is that we will make this public when we open source noms.

## Installing

To be able to install private modules you need to be a member of the @attic [npm orginization](https://docs.npmjs.com/orgs/what-are-orgs). To become a member, follow these steps:

1. Create an account at [npmjs.com](https://npmjs.com)
2. Notify aa with your npm user name so that he can add you to that organization.
3. On the command line, authenticate using `npm login`

You can verify that you are authenticated using `npm whoami`

## Publishing

If you have made changes to https://github.com/attic-labs/noms/js/ you might want to consider publishing a new npm package. If you have made any changes to the API that is not backwards compatible, update the major version, if you added a new API or made backwards compatible changes to the API, update the minor version. You can update the npm version using `npm version major`, `npm version minor` or `npm version patch` (or you can update package.json manually). Once that is done you can build and publish a new version with:

```
npm publish
``` 