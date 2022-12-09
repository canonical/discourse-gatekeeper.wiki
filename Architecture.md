Below is a in-depth discussion of the high level architecture of the GitHub action.

# Overview

The action primarily functionality is:

* Interpret documentation stored in the `docs` directory
* Interpret documentation stored on discourse
* Compare the documentation state of the `docs` directory and on discourse to derive the changes that need to be made
* Execute the changes

The following sections discuss each of those in more detail.

# Interpret documentation stored in the `docs` directory

The `docs` directory is made up of directories and markdown files. The `index.md` file is a special file because the contents of this file are not part of the documentation. Instead, it is an optional file whose contents will be only posted to the index post for a charm on discourse.

The following attributes of the `docs` directories and its files and subdirectories have meaning:

* The directory and file name determine:
  * the order they are displayed on the navigation table
  * For directories and empty files, the title of the grouping on the navigation table
* The file and directory hierarchy determines the groupings. Each file and sub-directory within a directory is interpreted to be within the grouping associated with that directory.
* The relative path to the `docs` directory determines the unique identifier for a grouping or page (broken into the hierarchy and replacing `/` with `-` for the relative path)
