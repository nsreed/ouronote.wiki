## Install license-checker

https://github.com/davglass/license-checker

```
yarn global add license-checker
```

or

```
npm install -g license-checker
```

## Run license-checker against ouronote

```bash
license-checker --production --customPath licenseFormat.json --json > projects/demo/src/assets/licenses.json
```