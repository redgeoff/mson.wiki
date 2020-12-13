The `test-utils` contains helper methods that you can use to test your actions. We recommend a test structure that:
1. Uses `compiler.newComponent()` to instantiate the JS code from MSON
1. Uses `testUtils.mockComponentListeners()` to mock the actions, globals, registrars, etc...
1. Executes the `.runListeners()` method on the component
1. Uses `testUtils.expectActsToContain()` to ensure that the proper actions were performed

See the [should reset password](https://github.com/redgeoff/mson/blob/15103bfa2065dc034461663c31465a14e8a9a402/src/aggregate/reset-password-editor.test.js#L55) test for a good example.