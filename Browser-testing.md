# Running the browser tests locally

## Prerequisites

- Install [Chromedriver](https://sites.google.com/a/chromium.org/chromedriver/) and [JDK] (http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) 8+

## Running the tests

```
npm start # run this in one tab
npm run selenium-server # this in another tab
npm run test:functional # and this in another tab
```

## Creating new tests

1. Add a new `feature` in `browser/test/functional/features`. Try to use high-level concepts in the language. 
1. Create `step` definitions in the `given.js`, `when.js` and `then.js` files in `browser/test/functional/steps`
1. `nodemon --exec npm run test:functional` will re-run your tests as you work on them.