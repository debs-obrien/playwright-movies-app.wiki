Summary of Test Files in `logged-in` Folder

### api.spec.ts
This file contains tests for API endpoints related to managing movie lists. It includes tests for creating a list, adding movies to a list, updating a list, and deleting a list. The tests ensure that the API responses are correct and that the list operations are performed successfully.

### login.setup.ts
This file contains a setup script for logging in a user and verifying profile access. It includes steps to navigate to the login page, fill in the username and password, submit the form, and verify that the user is logged in by checking the visibility of the "Create New List" link. The storage state is saved to persist the login session for subsequent tests.

### manage-lists-before-each.spec.ts
This file contains tests for managing movie lists with setup steps executed before each test. It includes tests for editing a list, adding and removing movies from a list, sharing a list, and deleting a list. The tests ensure that the list operations are performed correctly and that the UI elements are updated accordingly.

### manage-lists-fixtures.spec.ts
This file contains tests for managing movie lists using fixtures. It includes tests for editing a list, adding movies to a list, verifying the updated list name and description, sharing a list, and deleting a list. The tests ensure that the list operations are performed correctly and that the UI elements are updated accordingly.
