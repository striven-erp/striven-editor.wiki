## Publishing for Striven Developers

### Before Publish

* Ensure remote ```origin``` is set to ```@striven-erp/striven-editor``` repository
* All changes are committed and pushed to ```origin/dev``` branch
* Update version in ```package.json``` to appropriate version
* All unit tests and automated tests are passing

### Publishing to NPM

Merge ```dev``` branch into the ```master``` branch.

```sh
$ git checkout master && git merge dev
```

Run ```npm``` publish command.

```sh
$ npm publish --access=public
```