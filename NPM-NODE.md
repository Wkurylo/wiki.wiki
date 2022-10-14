## 1. Check for npm configuration / where is looking for packages

`npm config list`
`npm config ls -l | grep registry`

## 2. Setup npm registry to point any private registry (if required)

`npm config set registry https://markopolo.isbank.is/repository/npm/`

## 3. Align package with package-lock.json

`remove node_modules and package-lock.json and run `npm install --force` `
`npm show @sth/ur-client versions`

## Errors

Check for npm packages cached [cache](https://docs.npmjs.com/cli/v8/commands/npm-cache)
Clean cache and re-run step in point 3