---
name: playwright-ui-api-test
description: Generate Playwright UI and API tests automatically from user's requirements and follow best practices for test automation.
---

## Rules
* MUST use `playwright MCP` for test validation and feedback.

## Workflow of playwright-ui-api-test skills
1. Receive user's requirements for the test scenario, including whether it is a UI or API test.
2. Analyze the requirements and determine the appropriate Playwright test structure
3. Generate the Playwright test code following best practices for test automation
   - Web UI tests should focus on user interactions, element visibility, and page navigation (best practices for locating elements, such as using data-testid attributes and by roles).
   - API tests should focus on request and response validation, status codes, and data integrity.
4. Provide the generated test code to the user for review and execution.
5. Assist the user with any modifications or enhancements to the test code as needed.
6. Validate the test results of UI test with Playwright MCP and provide feedback to the user for any necessary adjustments
   - if test fails, try to identify the cause of the failure and suggest possible fixes or improvements to the test code until the test passes successfully.

## Project Structure with POM (Page Object Model)
```
tests
  ├── ui
  │   └── feature_name
  │       └── example-ui.success.spec.ts
  │       └── example-ui.fail.spec.ts
  └── api
      └── example-api.spec.ts
src
  └── pages
      └── example-page.ts
  └── fixtures
      └── example-fixture.ts
  └── datas
      └── example-data.ts
      └── example.csv
```

## Best Practices for Playwright Test Automation

- Organize tests using the Page Object Model (POM) to improve maintainability and readability.
- Separate UI and API tests into different directories for better structure.
- Follow best practices for locating elements in UI tests, such as using data-testid attributes and by roles.
- Use authentication and authorization mechanisms appropriately in both UI and API tests such as use storage/cookies for tokens and session management.
- Use descriptive test names to clearly indicate the purpose and expected outcome of each test.
- Keep test data and fixtures separate from test logic to facilitate reusability and easier updates.
- Validate test results and handle failures gracefully, providing meaningful error messages.
- Regularly review and refactor test code to follow best practices and improve test reliability.
- Use Playwright's built-in features for handling asynchronous operations, waiting for elements, and managing browser contexts effectively.
- Leverage Playwright's test fixtures to set up and tear down test environments consistently.
- Implement proper error handling and logging to facilitate debugging and test maintenance.
- Keep tests independent and idempotent to ensure reliable and repeatable test execution.