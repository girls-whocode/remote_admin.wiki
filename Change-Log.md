# Change Log

## Aug. 29, 2023
This commit includes several code changes:

1. In the `README.md` file, a new entry for "Menu Map" was added to the table of contents.

2. In the `ra_fileops.sh` file, the `select_option` function was called with the `db_files` array instead of the `search_dir` array.

3. In the `ra_hostops.sh` file, the `CONFILES` variable was commented out, and two shellcheck disable comments were added. Additionally, the wording in the `select_hosts` function was changed by adding "No items selected..." message.

4. In the `ra_menu.sh` file, the "Load Server Database" option in the `remote_menu` function was renamed to "Server Databases". Two menu options were removed, and the function `database_menu` was added as a replacement for the removed options.

5. In the `ra_menu.sh` file, the `database_menu` function was added. This function displays a menu for managing server databases, including options to load a database, create a database, modify a database, delete a database, return to the system menu, view the help manual, and exit the application.

6. In the `ra_menu.sh` file, the `modify_db_menu` function was added. This function displays a menu for modifying a database, including options to add a server, remove a server, modify a server, edit a database file, return to the database menu, view the help manual, and exit the application.

7. In the `ra_menu.sh` file, the `remote_menu` function was updated to call the `database_menu` function instead of the removed options.

The commit message indicates that these changes involve moving the search directory file structure to `ra_fileopts.sh`, adding a menu map to the README file, changing the `select_options` function to find `db_files`, adding shellchecks to `ra_hostopts.sh`, adding "No items selected..." to `hostopts.sh`, changing wording in the main menu, adding a modify database menu, and adding a new `menu_map.md` file.

## Aug. 28, 2023
This commit includes changes to multiple files as described below:

1. In the README.md file: 
   - An Action Menu screenshot was added. The commit message suggests that this screenshot provides an illustration of the Action Menu.

2. In the bin/ra_menu.sh file:
   - The lines that print the hostname and horizontal separator in the action menu function were removed. 

3. In the documents/images folder:
   - A new file called action_menu.png was added. The commit message implies that this image is the screenshot of the Action Menu.

4. In the var/logs/ra_2023-08-28.log file:
   - Several lines were added at the end of the file, indicating the loading of configuration files, startup completion, system diagnostics, and the closing of the remote admin. These log entries provide insights into the operations of the system.

Overall, these changes involve adding the Action Menu screenshot and removing unnecessary lines in the ra_menu.sh file, and adding log entries related to the configuration, startup, and diagnostics processes. It seems that these changes were made to improve the interface, fix a visual inconsistency, and enhance the logging functionality of the system.

## Apr. 28, 2023
The code changes in this commit add a section to the README file titled "Contributing to Remote Admin 2.0". This section provides guidelines for users who are interested in contributing to the Remote Admin project. 

The added section includes information on how to get started with contributing, such as forking the repository, cloning the forked repository, and adding the original repository as an upstream repository. It also provides instructions on making changes, running tests, committing changes with descriptive commit messages, pulling the latest changes from the main project, and resolving merge conflicts.

The commit message "Added contributing to README" indicates that this change was made to include information related to contributing in the README file. This suggests that the author of this commit wanted to encourage users to contribute to the project and provide them with clear guidelines on how to do so.

## Apr. 28, 2023
The changes in this commit include the addition of a README.md file and some image files, fixing some old code related to bars, and adding a loading script.

In the `README.md` file, the changes include adding headers for different sections of the document such as "Overview", "Main Menu", "Remote Systems Menu", "Local Systems Menu", etc. Each section provides information about the corresponding menu and its options in the application. It also includes information on prerequisites and usage of the application. Additionally, screenshots and information about support and contributions have been added.

In the `bin/ra_actions.sh` file, the changes involve removing some print statements that were used to display connection information during a vulnerability scan. The code has been cleaned up to remove unnecessary print statements.

In the `bin/ra_connectiontest.sh` file, the changes involve removing print statements that were used to display connection information during a connection test. The code has been cleaned up to remove unnecessary print statements.

In the `bin/ra_fileops.sh` file, the changes involve removing print statements that were used to display connection information during file operations. The code has been cleaned up to remove unnecessary print statements.

Overall, these changes have improved the readability and usability of the application's documentation, fixed some old code related to bars, and improved the loading script.

---

Apr. 28, 2023
Pushed all the scripts to the repository.