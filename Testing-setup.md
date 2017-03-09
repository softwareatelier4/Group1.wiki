### Setup
1. Go to the root of the project folder
2. `npm install -g istanbul` (for code coverage)
3. `npm install -g phantomjs-prebuilt` (for functionality testing)

### Testing
* All, including install: `./test.sh` or `sh test.sh`
* Just run tests: `npm test`, then close the server when finished (`Ctrl+C`)
* Test code: `npm run test-mocha`
* Test functionality: `npm run test-nightwatch`

> Note: `test.sh` might fail the first time, try to run it again and see if it works