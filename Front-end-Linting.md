Using linters allows for static analysis that checks code for readability, maintainability, and functionality errors. We use two popular linting tools for front-end linting - [TSLint for typescript (ex. angular)](https://palantir.github.io/tslint/) and [ESLint for javascript](https://eslint.org/). These are both updated and widely supported libraries that are easy to customize and use.

## How do I use a linter?
The [DMC angular template](https://github.com/ChicagoDMC/generator-ng) already has TSLint installed and configured for easy use. Otherwise, either tool can be easily installed via npm and run from the command line.

## Linting Rulesets

* Typescript - Currently we extend off of both the tslint recommended ruleset and [codelyzer](https://github.com/mgechev/codelyzer) for angular projects, with some custom rules sprinkled in.

* ESLint - We use ESLint's recommended ruleset

[Our standardized TSLint config file is here](https://github.com/ChicagoDMC/generator-ng/blob/master/generators/app/templates/ng-template-core/ng-template/ClientApp/tslint.json)

### [Want to add or change a custom rule? - Open an issue in the generator](https://github.com/ChicagoDMC/generator-ng)

# Pre-commit linting




