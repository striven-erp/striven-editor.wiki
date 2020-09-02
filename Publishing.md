## Publishing for Striven Developers

### Before Publish

* [] Ensure remote ```origin``` is set to ```@striven-erp/striven-editor``` repository
* [] All changes are committed and pushed to ```origin/dev``` branch

### Publishing to NPM

To update the package, run the following script:

```sh
$ npm run publish
```

The following will happen:

1. Switch to ```master``` branch
2. Pull ```origin/master``` and merge ```dev``` branch
3. Push changes to ```origin/master``` to update the ```@striven-erp/striven-editor``` repository
4. Run ```build``` script to build editor for production
5. Publish npm module
6. Switch back to ```dev``` branch