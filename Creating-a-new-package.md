This guide explains how a new SolidLabLib package can be created.

We assume that you have already forked the project, cloned it locally, and created a new feature branch.

## Adding a package

This project is managed as a monorepository, which means that multiple packages are contained within a single GitHub repository for easier management.
A new package can be created by adding a new directory within `packages/`, such as `packages/helloWorld`.

## Required files

After creating a new directory, you can create all required files.
The easiest way to do this is by copying the contents of another package (such as `packages/idp/`), and modifying them where needed.

The required files in a package are the following:
* `package.json`: The metadata file of the npm package.
* `README.md`: The description of the package.
* `lib/index.ts`: The entrypoint of your package. All classes and functions you create should be exported through here.
* `light.ts`: The entrypoint of your light version of your package.
* `test/`: Unit tests for your package.

## Add implementation

Logic can be implemented in one or more files within the `lib/` directory.
For example, if you want to create a new function `sayHello`, you can create a new `lib/sayHello.ts` file for this in `packages/helloWorld/`.

## Test

All logic in your new package must be tested with 100% test coverage.
For this, you can create new test files in `test/`.
Make sure that your test files follow the pattern `test/*-test.ts`.

## Making a pull request

Before making a commit, make sure that all your tests pass, and all linter errors are resolved.
Then, you can push your changes to your fork, and create a pull request on this repository.