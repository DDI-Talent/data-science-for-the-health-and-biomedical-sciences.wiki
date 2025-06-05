Welcome to the website-ug-data-science wiki!

This guide provides step-by-step instructions for updating the Data Science for Health and Biomedical Sciences website using RStudio and GitHub.

## Prerequisites

1.  R (version 4.0 or later)
2.  RStudio (latest version recommended)
3.  Git
4.  GitHub account with access to the repository
5.  Quarto CLI (installed automatically when you install the `quarto` R package)

## Getting Started

### 1. Clone the Repository

1.  Open RStudio
2.  Go to `File` \> `New Project` \> `Version Control` \> `Git`
3.  Enter the repository URL: `https://github.com/DDI-Talent/website-ug-data-science.git`
4.  Choose a local directory for the project
5.  Click "Create Project"

### 2. Install Required Packages

Run the following in the R console:

``` r
install.packages(c("quarto", "staticryptR", "fontawesome"))
```

## Updating Website Content

### 1. Editing Existing Pages

1.  In the Files pane (usually bottom-right in RStudio), navigate to the file you want to edit
2.  Click on the file (`.qmd` extension) to open it
3.  Make your changes using R Markdown or Quarto syntax
4.  To preview your changes, click the "Render" button in the top-right of the editor

### 2. Adding New Pages

1.  Go to `File` \> `New File` \> `Quarto Document`
2.  Choose the appropriate format (usually HTML)
3.  Add your content using R Markdown/Quarto syntax
4.  Save the file with a `.qmd` extension in the appropriate directory
5.  Update the `_quarto.yml` file to include the new page in the navigation

### 3. Updating Navigation

1.  Open `_quarto.yml`
2.  Locate the `navbar` section
3.  Add or modify menu items as needed
4.  Save the file

## Previewing Your Changes

1.  To preview the entire site locally, click the "Render Website" button in the Build pane (usually top-right)

2.  Or run in the console:

    ``` r
    quarto_preview()
    ```

3.  The site will open in your default web browser

## Version Control with Git (RStudio)

### 1. Making Changes

1.  After making changes, go to the Git tab in the top-right pane
2.  Check the boxes next to the files you want to stage
3.  Write a descriptive commit message
4.  Click "Commit"

### 2. Pushing Changes to GitHub

1.  After committing, click the green up arrow to push your changes
2.  Enter your GitHub credentials if prompted

### 3. Updating from GitHub

1.  Click the blue down arrow to pull the latest changes
2.  Resolve any merge conflicts if they occur

## Publishing Updates

1.  Push your changes to the `main` branch
2.  The site is automatically published to GitHub Pages from the `docs` directory
3.  Visit the site at: https://ddi-talent.github.io/website-ug-data-science/

## Troubleshooting

-   If the site doesn't render correctly, check the R Markdown console for errors
-   Ensure all required packages are installed
-   Make sure all file paths in `_quarto.yml` are correct
-   If you encounter Git issues, try restarting RStudio

## Getting Help

For additional help: - Quarto documentation: https://quarto.org/ - R Markdown documentation: https://rmarkdown.rstudio.com/ - GitHub Guides: https://guides.github.com/

------------------------------------------------------------------------

*Last updated: June 2024*

