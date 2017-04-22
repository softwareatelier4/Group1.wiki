### Setup
1. Go to the root of the project folder
2. `npm install -g istanbul` (for code coverage)
3. `npm install -g phantomjs-prebuilt` (for functional testing)

### Testing
* Run complete tests, including installations: `npm test`
* Run complete tests, without installations: `npm run test-fast`
* Run only `mocha` tests: `npm run test-mocha`
* Run only UI tests: `npm run test-nightwatch`
* Do **NOT** use `./test.sh` as it is exclusively for Jenkins

> Note: `npm test` might fail the first time, try to run it again and see if it works