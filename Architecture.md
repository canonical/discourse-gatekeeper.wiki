Below is a in-depth discussion of the high level architecture of the GitHub action.

# Overview

The action primarily functionality is:

* Interpret documentation stored in the `docs` folder
* Interpret documentation stored on discourse
* Compare the documentation state of the `docs` folder and on discourse to derive the changes that need to be made
* Execute the changes

The following sections discuss each of those in more detail.

# Interpret documentation stored in the `docs` folder