# Image Gallery

Relative paths building assignment.

## Introduction

In this assignment, you will be fixing the paths to service files, images, and pages of a Digital Art website. The website showcases modern frontend features, including mobile responsiveness using media queries, a Flexbox layout, mobile navigation, and CSS transparency.

To preview the app, simply click the "Go Live" button found in the VSCODE status bar. This will open your webpage in your browser.

<!-- TODO: Record a video -->

Before you begin, it is recommended to watch the [introductory video]().

After completing the assignment, feel free to explore the CSS and JS files to get a glimpse of the technologies you will learn in future modules of the Devslopes curriculum.

## Learning Objectives

This assignment should prove that a student is able to:

- [ ] Use relative paths based on the current file location.
  - Half step.
  - Full step.
- [ ] Use relative paths based on the project root.
- [ ] Link files to your static HTML website.
  - CSS files.
  - JS files.
  - Images.
- [ ] Construct paths to navigate through pages of a static website.

## Standard requirements

- [ ] Download the zipped project file, and extract it
- [ ] Move the extracted folder into the project's storage and open the project in VSCode using the terminal
- [ ] Initialize playwright and install project packages
  - [ ] Use `npm i` to install packages
  - [ ] Use `npx playwright install chromium` to install the browser environment for testing
  - [ ] Use `npx playwright install-deps` to install test environment dependencies
- [ ] All the tasks of the "Specific requirements" section MUST be solved
- [ ] **The project's file/folder structure should NOT be edited!**
- [ ] All the tests MUST pass. Fix the errors in case they don't BEFORE you submit (acceptance criteria)

  - [ ] Use `npx playwright test` to run all tests in the terminal
  - [ ] Use `npx playwright test <test-file-name>` to run a specific page tests file. All pages test files are located in the /tests/ folder

    - `npx playwright test main-page-tests.spec.js` to run index.html file tests
    - `npx playwright test modern-design-page-tests.spec.js` to run modern-design.html file tests
    - `npx playwright test nature-page-tests.spec.js` to run nature.html file tests
    - `npx playwright test plants-page-tests.spec.js` to run plants.html file tests
    - `npx playwright test space-page-tests.spec.js` to run space.html file tests

  - [ ] Use `npx playwright test --ui` to run the tests with GUI
  - [ ] Use `npx playwright show-report` to see the latest report in the browser

- [ ] VSCode IDE MUST have 0 problems listed
- [ ] The code MUST be formatted with Prettier
- [ ] Compress (zip) the project folder and submit it through the assignment form, when finished.

## Specific requirements

**For the index.html file:**

- [ ] Connect the scripts.js file
- [ ] Connect the layout.css file
- [ ] Connect the images-list.css file
- [ ] Add the image file path for each gallery item's image
  - Plants: plant-image.jpg
  - Nature: nature-image.jpg
  - Modern Design: design-image.jpg
  - Space: space-image.jpg
- [ ] Add the detail page path for each gallery item's "Details" link:
  - Plants: plants.html
  - Nature: nature.html
  - Modern Design: modern-design.html
  - Space: space.html
- [ ] Add the detail page path for each top navigation item:
  - Plants: plants.html
  - Nature: nature.html
  - Modern Design: modern-design.html
  - Space: space.html

**For each page:**

- [ ] Connect the scripts.js file
- [ ] Connect the layout.css file
- [ ] Connect the image-detail.css file
- [ ] Add the path to the image to let it show up
  - Plants: plant-image.jpg
  - Nature: nature-image.jpg
  - Modern Design: design-image.jpg
  - Space: space-image.jpg
- [ ] Add the detail page path for each top navigation item:
  - Plants: plants.html
  - Nature: nature.html
  - Modern Design: modern-design.html
  - Space: space.html
- [ ] Add the path to the index.html file for the "Back to Home Page" link
- [ ] Add the absolute unsplash.com path to the collection page for the "More \<collection-name\> Images" link.
  - [More Plants Images](https://unsplash.com/s/photos/plants)
  - [More Nature Images](https://unsplash.com/s/photos/nature)
  - [More Space Images](https://unsplash.com/s/photos/space)
  - [More ModernDesign Images](https://unsplash.com/s/photos/modern-design)
- [ ] Add the detail page path for each bottom navigation item:
  - Plants: plants.html
  - Nature: nature.html
  - Modern Design: modern-design.html
  - Space: space.html
