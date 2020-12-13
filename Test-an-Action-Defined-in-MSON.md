The `test-utils` contains helper methods that you can use to test your actions. We recommend a test structure that:
1. Uses `compiler.newComponent()` to instantiate the JS code from MSON
1. Uses `testUtils.mockAction()` to mock the actions and any globals
1. Executes the `.run()` method on the action
1. Uses `testUtils.expectActsToContain()` to ensure that the proper actions were performed

See the [should log in to app and redirect when redirectAfterLogin](https://github.com/redgeoff/mson/blob/dbde701187c1aca61eaa448ca62c85521fbceed7/src/actions/log-in-to-app-and-redirect.test.js#L48) test for a good example.