## Install

```
$ npm i --save-dev jest
```

## Run test

```
# package.json
{
  ...,
  "scripts": {
    "test": "jest"
  },
  ...,
}
```

```
# src/__tests__/sample.test.js
test('sample test', () => {})
```

```
$ npm t

> jest-react-babel@1.0.0 test /home/murajun1978/dev/js-test/jest-react-babel
> jest

 PASS  src/__tests__/sample.test.js
  ✓ sample test (1ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        0.575s, estimated 1s
Ran all test suites.
```

## Use Babel

```
$ npm i --save-dev @babel/core @babel/preset-env babel-core@7.0.0-bridge.0
```

```
# .babelrc
{
  "env": {
    "test": {
      "presets": [
        ["@babel/preset-env", { "modules": "commonjs" }]
      ]
    }
  }
}
```

```
# src/utils.js
export const testUtil = () => 'test util'
```

```
# sample.test.js
import { testUtil } from '../utils'

test('test util', () => {
  expect(testUtil()).toEqual('test util')
})
```

## Use jsdom

### testEnvironment
- jsdom is default 

```diff
# sample.test.js
import { testUtil } from '../utils'

test('test util', () => {
  expect(testUtil()).toEqual('test util')
})

+test('use jsdom in this test file', () => {
+  const element = document.createElement('div');
+  expect(element).not.toBeNull();
+});
```

```
$ npm t

> jest-react-babel@1.0.0 test /home/murajun1978/dev/js-test/jest-react-babel
> jest

 PASS  src/__tests__/sample.test.js
  ✓ test util (3ms)
  ✓ use jsdom in this test file (1ms)

Test Suites: 1 passed, 1 total
Tests:       2 passed, 2 total
Snapshots:   0 total
Time:        0.597s, estimated 1s
Ran all test suites.
```

## Mock window

```diff
# jest-setup.js
+global.window.URL = {
+  createObjectURL: function(file) {
+    return file.preview;
+  }
+};
```

```diff
# jest.config.js
module.exports = {
  testEnvironment: 'jsdom',
+  setupTestFrameworkScriptFile: '<rootDir>/jest-setup.js',
}
```

```diff
# sample.test.js
...

+test('URL.createObjectURL', () => {
+  const file = { preview: 'blob:http://example.com' }
+  expect(URL.createObjectURL(file)).toEqual(file.preview)
+})
```

```
$ npm t

> jest-react-babel@1.0.0 test /home/murajun1978/dev/js-test/jest-react-babel
> jest

 PASS  src/__tests__/sample.test.js
  ✓ test util (2ms)
  ✓ use jsdom in this test file (1ms)
  ✓ URL.createObjectURL (1ms)

Test Suites: 1 passed, 1 total
Tests:       3 passed, 3 total
Snapshots:   0 total
Time:        0.802s, estimated 1s
Ran all test suites.
```