# Overview
This project includes a comprehensive suite of end-to-end tests designed to ensure the robustness and reliability of the Movies App. The tests are written using Playwright and cover a wide range of scenarios, including authentication, search, sorting, API interactions, and more. This wiki will help you understand the structure of the tests folder, the types of tests it contains, and what you can learn from it.

## Folder Structure
The [tests](vscode-file://vscode-app/Applications/Visual%20Studio%20Code%20-%20Insiders%202.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) folder is organized as follows:

```md
tests/
├── helpers/
│   ├── helper files used across tests
├── logged-in/
│   ├── all tests that require user to be logged in including the setup test
├── logged-out/
│   ├── all tests that do no require a user to be logged in
└── mocks/
    ├── all mock data used for testing
```

## Helpers
The helpers folder contains utility functions that are used across multiple test files. These functions help with common tasks such as creating lists, adding movies, and navigating the app.

* list-utilities.ts: Contains utility functions for managing movie lists.
* list-test.ts: Contains helper functions for list-related tests.

## Logged-In Tests
The logged-in folder contains tests that require the user to be logged in. These tests focus on managing movie lists and other authenticated actions.

* manage-lists-before-each.spec.ts: Tests for creating and managing movie lists, with setup steps that run before each test.
* manage-lists.spec.ts: Additional tests for managing movie lists.

## Logged-Out Tests
The logged-out folder contains tests that do not require the user to be logged in. These tests cover general app functionality such as browsing movies, sorting, and API interactions.

* api.spec.ts: Tests for interacting with the TMDB API.
* movie-aria-snapshots.spec.ts: Tests for verifying ARIA attributes and accessibility of movie details.
* movie-list.spec.ts: Tests for browsing and interacting with movie lists.
* sort-by.spec.ts: Tests for sorting movies by different criteria.

## Mocks
The mocks folder contains JSON files used to mock API responses. These files are used in tests to simulate different scenarios and ensure consistent test results.

* sort-by-original-title.json: Mock data for sorting movies by original title.
* sort-by-release-date.json: Mock data for sorting movies by release date.
* sort-by-vote-average.json: Mock data for sorting movies by vote average.

## What You Will Learn
By exploring the tests in this folder, you will learn:

* How to write end-to-end tests with Playwright: Understand the basics of Playwright and how to use it to write reliable tests for your application.
* How to structure your tests: Learn how to organize your tests into logical folders and files, making them easy to maintain and understand.
* How to use test helpers: Discover how to create and use helper functions to simplify your tests and reduce code duplication.
* How to mock API responses: Learn how to use mock data to simulate different scenarios and ensure consistent test results.
* How to test authenticated actions: Understand how to write tests for actions that require user authentication, such as managing movie lists.
* How to verify accessibility: Learn how to write tests that verify ARIA attributes and ensure your application is accessible to all users.

## Running the Tests
To run the tests, use the following command:

```bash
npx playwright test
```

You can also run the tests in UI mode to walk through a trace of each test:

```bash
npx playwright test --ui
```

Alternatively, you can run the tests directly in VS Code with the Playwright VS Code extension.

## Conclusion
The end-to-end tests in this project provide a comprehensive guide to writing reliable and robust tests for your application. By exploring the tests and the structure of the tests folder, you will gain valuable insights into best practices for writing and organizing end-to-end tests. Happy testing.