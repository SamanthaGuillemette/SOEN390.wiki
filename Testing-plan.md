## Unit testing:
Unit testing is the most fundamental type of test that guarantee a unit of code function properly on its own. A unit test is the smallest testable part of an application. The main purpose is to test each function or component as soon as they are constructed. A unit test usually has one or more inputs and produces a single output. 

Jest's main focus is on the simplicity of the provided functions and good support for large web applications. It works with web applications using Babel, TypeScript, Node.js, React, Angular, Vue.js, Svelte, and more. We chose Jest since it is an already established framework in the JavaScript ecosystem. In addition, their documentation is very clear and concise. Thus, the learning curve for developers would be less compared to other unit testing frameworks.

Some of the obvious benefits of using Jest for unit testing are:
- Improve the overall quality of the codebase.
- Ensure code reusability and reliability.
- Help seamless integration with other modules/components.

## End-to-end testing:
End-to-end testing is a common methodology used in the software development process to test if an application works well under product-like circumstances and with data that replicates live settings. The goal is to create a realistic experience that follows the steps of a real user scenario. To fully validate the system, testing should not only be performed on the system under test, but also on any other sub-systems that are related.

We chose Cypress because it is one of the most famous end-to-end testing frameworks in the JavaScript ecosystem. Compared to other similar frameworks such as Selenium or Splinter, Cypress takes much less time to learn and much less code to write in order to achieve the same results. In addition, Cypress also comes with extra functionalities to help developers observe the testing steps visually which is very convenient to pinpoint exactly where the test failed (if it happened).

Some of the "best-selling" features that are packed with Cypress:
- Time travel: Cypress can take snapshots as it runs the test suite.
- Debugging: Readable and traceable errors.
- Automatic waiting: Waits for commands and assertions before moving on.
- Spies, stubs, and clocks: Verify and control the behavior of functions, server responses, or timers.
- Network Traffic Control: Control, stub, and test edge cases without involving the server.
- Screenshots and videos: View screenshots were taken automatically on failure.
- Cross browser Testing: Run tests within Firefox or Chrome browsers locally

## Acceptance testing:
Manual test

## Testing procedure:
### 1. Automated workflow
Using Travis CI

### 2. Manual workflow
Verify the acceptance test cases for each user story.

## Bug tracking:
### Classification
### Bug report