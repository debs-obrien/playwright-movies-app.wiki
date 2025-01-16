### Introduction
This repository provides a comprehensive guide to writing Playwright tests, covering a wide range of scenarios to ensure your application is robust and reliable. The source code is a demo Movies App built with Next.js and React, utilizing the [The Movie Database (TMDB)](https://www.themoviedb.org/) API for testing purposes. This project is a fork of [next-movies](https://github.com/debs-obrien/next-movies).

### Getting Started
1. **Clone the Repository:**
   ```bash
   git clone https://github.com/debs-obrien/playwright-movies-app.git
   cd playwright-movies-app
   npm install
   ```

2. **Environment Setup for Login Tests:**
   - Rename the `.env.example` file to `.env`, which already contains the necessary variables.

### Project Structure
Here is an overview of the project's structure:
- `movies-app/`: Contains the source code of the Movies App.
- `tests/`: Contains Playwright tests.

### Running Tests
1. **Run the Tests:**
   ```bash
   npx playwright test --ui
   ```
2. **Run the Tests in VS Code:**
   - Use the [Playwright VS Code extension](https://marketplace.visualstudio.com/items?itemName=ms-playwright.playwright).

### Contributing
Guidelines for contributing to this repository:
1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Commit your changes.
4. Push to the branch.
5. Create a pull request.

### FAQ
1. **How do I run the app locally?**
   - Make sure port 3000 is available. Use the following commands:
     ```bash
     npm run dev        # for development build
     npm run build      # for production build
     npm run start      # to start the project
     ```