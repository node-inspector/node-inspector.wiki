## Getting your code into Node Inspector

The only "official" Node Inspector repository is https://github.com/node-inspector/node-inspector. For code, docs, tests, or anything else, node-inspector/node-inspector is the repository where all patches have to end up if they are going to be in the release. To submit a patch fork the repository and send a pull request via github to node-inspector/node-inspector.

## Some participation guidelines
* Miguel de Icaza has a good post on [Open Source Contribution Etiquette](http://tirania.org/blog/archive/2010/Dec-31.html) that is worth reading, as the guidance he gives applies well to Node Inspector.
* Create a github issue for large changes and discuss the change there before coding
* Javascript code style should follow [Google's JavaScript style guide](http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml) and be run through the linter. `npm run lint` to validate, you need to have GJsLint installed.

## Testing

Node Inspector comes with an automated test suite run via "npm test". The tests are written in BDD style using [mocha](http://visionmedia.github.io/mocha/) and [chai](http://chaijs.com/api/bdd/).

## Git commits/patches
1. the first line should be maximum 50 columns
1. the second line should be blank
1. any additional lines should not exceed 72 columns.
1. should have the author field properly filled out with your full name and email address.

To generate patch files:

1. Clone the [git repository](https://github.com/node-inspector/node-inspector).
1. Create a branch for you change/feature off of the master branch.
1. Make your change. Remember to update tests as well as code!
1. Commit your change and push it to github.
1. Use github's pull requests to submit the patch.