Code style conventions help to standardise a codebase when it is being worked on by multiple people in a team. It saves time and mental overhead by increasing familiarity when switching projects.

Linters help with this by issuing warnings and errors when editing files, and often times can fix the issues for you. Combined with git hooks and/or test commands, we can even prevent non-passing commits from landing or the build from passing.

We have developed a fairly standard linting setup using flake8 for Python/Django projects and eslint for JavaScript/React projects with config based on PEP8 and the Airbnb config respectively.