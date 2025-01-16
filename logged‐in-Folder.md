### Summary of Test Files in `logged-in` Folder

#### `api.spec.ts`
This file contains tests for API interactions related to movie lists. It uses Playwright's `request` and `context` objects to perform API requests and validate responses.

Key Tests:
- **Create a List**: Creates a new list with a specified name and description.
- **Add Items to List**: Adds movies to the created list.
- **Verify List Contents**: Checks that the list contains the expected movies.
- **Check Account Lists**: Verifies that the account's lists include the newly created list.
- **Delete List**: Deletes the created list and ensures it is removed.

#### `login.setup.ts`
This file sets up the login process for tests that require an authenticated user. It ensures that the user is logged in before running the tests.

Key Steps:
- **Navigate to Login Page**: Opens the login page.
- **Perform Login**: Fills in the login form and submits it.
- **Verify Login**: Checks that the user is successfully logged in.

#### `manage-lists-before-each.spec.ts`
This file contains tests for managing movie lists, with setup steps that run before each test. It uses Playwright's `beforeEach` hook to create a list and open the lists page before each test.

Key Tests:
- **Create Multiple Lists**: Creates multiple lists and verifies their creation.
- **Edit List**: Edits the name and description of an existing list.
- **Add and Remove Movies**: Adds and removes movies from a list and verifies the changes.
- **Share List**: Shares a list and verifies the share dialog.
- **Delete List**: Deletes a list and ensures it is removed.

#### `manage-lists-fixtures.spec.ts`
This file extends the base Playwright test with a custom fixture `listPage` that provides a `Page` instance prepopulated with a list of movies. The fixture performs several setup steps, including creating a page, creating lists, adding movies to the lists, and adding images to the first movie in each list.

Key Tests:
- **Edit List**: Edits the name and description of an existing list.
- **Add Movies**: Adds movies to a list and verifies their addition.
- **Delete Movies**: Deletes movies from a list and verifies their removal.
- **Share List**: Shares a list and verifies the share dialog.
- **Delete List**: Deletes a list and ensures it is removed.
