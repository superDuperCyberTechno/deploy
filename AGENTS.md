This project contains a bash deployment script for websites, designed to be source-agnostic. Uses boilerplate config files for different templates, downloaded from the public GitHub repository. Uses rsync to synchronize files and SSH to manage permissions and execute external commands with deployment server.

When working on this project, follow these rules...
- Maintain concise and easy to read comments, across the source code
- Automatically maintain the semantic versioning and notify the user when doing so
- For all shell code, follow the Google Shell Style Guide: https://google.github.io/styleguide/shellguide.html
- When adding config variables, make sure the update includes sane defaults in order to maintain backwards compatibility with older config files
- When updating the semantic version, make sure to update the version number everywhere (including the script itself, README.md etc.)
