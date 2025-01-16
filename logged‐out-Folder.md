Summary of Test Files in `logged-out` Folder

## api.spec.ts
This file contains tests for API interactions related to movie categories and sorting. It uses Playwright's `request` object to perform API requests and validate responses.

- **First Popular Movie**: Fetches the first popular movie and checks the order of popularity.
- **First Top Rated Movie**: Fetches the first top-rated movie and checks the order of ratings.
- **Movie Sorted by Popularity**: Fetches movies sorted by popularity and verifies the order.
- **Movie Sorted by Vote Average**: Fetches movies sorted by vote average and verifies the order.

## auth.spec.ts
This file contains tests for authentication-related features. It ensures that the login and logout functionalities work as expected.

- **Login**: Tests the login process with valid credentials.
- **Logout**: Tests the logout process and verifies that the user is logged out.

## dark-mode.spec.ts
This file contains tests for the dark mode feature. It verifies that the dark mode can be toggled and that the UI updates accordingly.

- **Enable Dark Mode**: Enables dark mode and checks the UI.
- **Disable Dark Mode**: Disables dark mode and checks the UI.

## movie-aria-snapshots.spec.ts
This file contains tests that verify the accessibility of movie-related pages using ARIA snapshots. It ensures that the ARIA roles and attributes are correctly set.

- **Movie List ARIA Snapshot**: Verifies the ARIA snapshot of the movie list page.
- **Movie Details ARIA Snapshot**: Verifies the ARIA snapshot of the movie details page.

## movie-list.spec.ts
This file contains tests for the movie list feature. It verifies that movies are correctly listed and that the details page can be accessed.

- **Verify Movie List**: Checks that the movie list contains the expected movies.
- **Verify Movie Details Page**: Clicks on a movie and verifies the details page.

## movie.spec.ts
This file contains tests for individual movie pages. It verifies that the movie details are correctly displayed.

- **Verify Movie Details**: Checks that the movie details page displays the correct information.
- **Verify Movie Cast**: Checks that the movie cast is correctly listed.

## navigation.spec.ts
This file contains tests for navigation-related features. It verifies that the navigation links work as expected.

- **Navigate to Home**: Clicks on the home link and verifies the navigation.
- **Navigate to Movies**: Clicks on the movies link and verifies the navigation.

## pagination.spec.ts
This file contains tests for pagination-related features. It verifies that the pagination controls work as expected.

- **Next Page**: Clicks on the next page button and verifies the navigation.
- **Previous Page**: Clicks on the previous page button and verifies the navigation.

## search.spec.ts
This file contains tests for the search functionality. It verifies that the search results are correctly displayed.

- **Search Movies**: Performs a search and checks the results.
- **Search No Results**: Performs a search with no results and verifies the message.

## sort-by.spec.ts
This file contains tests for sorting movies by different criteria. It verifies that the sorting functionality works as expected.

- **Sort by Average Votes**: Sorts movies by average votes and verifies the order.
- **Sort by Original Title**: Sorts movies by original title and verifies the order.
- **Sort by Release Date**: Sorts movies by release date and verifies the order.
- **Sort by Popularity**: Sorts movies by popularity and verifies the order.