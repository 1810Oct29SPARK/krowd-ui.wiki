This page is for known bugs and how to fix them.

Jenkins + UI

Linit error is keeping the project from performing a proper build.

Git 

When the project was being made we had an invalid gitignore file.
We fixed this by removing the node modules from the dev and master branches and updating our gitignore to check for them.