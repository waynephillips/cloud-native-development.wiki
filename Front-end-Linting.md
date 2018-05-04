Using linters allows for static analysis that checks code for readability, maintainability, and functionality errors. We use two popular linting tools for front-end linting - [TSLint for typescript (ex. angular)](https://palantir.github.io/tslint/) and [ESLint for javascript](https://eslint.org/). These are both updated and widely supported libraries that are easy to customize and use.

## How do I use a linter?
The [DMC angular template](https://github.com/ChicagoDMC/generator-ng) already has TSLint installed and configured for easy use. Otherwise, either tool can be easily installed via npm and run from the command line.

## Linting Rulesets

* Typescript - Currently we extend off of both the tslint recommended ruleset and [codelyzer](https://github.com/mgechev/codelyzer) for angular projects, with some custom rules sprinkled in.

[Our standardized TSLint config file is here](https://github.com/ChicagoDMC/generator-ng/blob/master/generators/app/templates/ng-template-core/ng-template/ClientApp/tslint.json)

* ESLint - We use ESLint's recommended ruleset

### [Want to add or change a custom rule? - Open an issue in the generator](https://github.com/ChicagoDMC/generator-ng)

# Pre-commit linting

Pre-commit linting consists of automated linting of your code whenever new code is added to your git repo (hence - pre-commit).

### Why do pre-commit linting?

From lint-staged's readme:
> Linting makes more sense when running before committing your code. By doing that you can ensure no errors are going into repository and enforce code style. But running a lint process on a whole project is slow and linting results can be irrelevant. Ultimately you only want to lint files that will be committed.

Ultimately this helps prevent "bad-code" from ever getting into your code-base in the first place!

### How is pre-commit linting done?

Good news! If you're using the DMC angular template, pre-commit linting (via git hooks) are included off the bat! If you're interested in including pre-commit linting in a project that doesn't have it yet or you're not using the generator to start a new front-end, we recommend [checking this PR - where we add pre-commit linting to ng-generator](https://github.com/ChicagoDMC/generator-ng/pull/23)

For reference, pre-commit linting is done via using the popular and awesome [husky](https://github.com/typicode/husky) and [lint-staged](https://github.com/okonet/lint-staged) dependencies