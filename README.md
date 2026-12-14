# Playwright UI and API Test Automation


## Initial playwright setup
```
$npm init playwright@latest
$npx playwright install
$npx playwright test 
```

## Create test specification for Agent Skills

* In folder `requirements` create a file for each feature, e.g., `login.md` for the login feature.

## Use Agent skills to generate tests

Web UI Testing
```
Use playwright-ui-api-test skill to generate tests from the specifications in the `requirements` folder.

Additional requirements
1. Try to mock API responses where possible to isolate UI tests from backend dependencies.
2. Ensure that the test specifications in the `requirements` folder are up-to-date and accurately reflect the expected behavior of the application.
```

API Testing
```
Use playwright-ui-api-test skill to generate API tests from the specifications in the `requirements` folder.

Additional requirements
1. Ensure that the API test specifications in the `requirements` folder are up-to-date and accurately reflect the expected behavior of the API.
```