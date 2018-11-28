## Jest
### Install

```
$ npm i --save-dev jest
```

### Run test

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

### Use Babel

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
