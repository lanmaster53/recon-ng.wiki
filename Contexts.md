The Recon-ng framework consists of several contexts, each providing a unique set of capabilities in addition to the capabilities available in all contexts. Below is a brief summary of some of the more interesting capabilities by context.

## Universal 

### Database Interaction

The `db` command provides an interface for the underlying database through several subcommands. The `db query` subcommand assists in managing and understanding the data stored in the database. Users are expected to know and understand Structured Query Language (SQL) in order to interact with the database via the `db query` command. The `db schema` command provides a graphical representation of the database schema to assist in building SQL queries. The `db schema` command creates the graphical representation dynamically, so as the schema of the database changes, so will the result of the command.

Every piece of information stored in the Recon-ng database is a potential input "seed" from which new information can be harvested. The `db insert` subcommand allows users to add initial records to the database which will become input for modules. Modules take the seed data, transform it into other data types, and store the data in the database as potential input for other modules. Database records can also be deleted using the `db delete` subcommand.

### Shell Commands

While the `shell` command and `!` alias give users the ability to run system commands on the local machine from within the framework, neither of these commands is necessary to achieve this functionality. Any input that the framework does not understand as a framework command is executed as a system command. Therefore, the only time that `shell` or `!` is necessary is when the desired command shares the same name as a framework command.

### Spooling Activity

A recorded session of all activity is essential for many penetration testers, but built-in OS tools like "tee" and "script" break needed functionality, like tab completion, and muck with output formatting. To solve this dilemma, the framework is equipped with the ability to spool all activity to a file for safe keeping. The `spool` command gives users the ability to start and stop spooling, or check the current spooling status. The destination file for the spooled data is set as a parameter of the `spool start` command, `spool start <filename>`. Use `help spool` for more information on the `spool` command.

### Recording Commands

Automating the framework using resource files is a powerful capability. To make it easy to create resource files, the framework is equipped with the ability to record commands. The `record` command gives users the ability to start and stop command recording, or check the current recording status. The destination file for the recorded commands is set as a parameter of the `record start` command, `record start <filename>`. Use `help record` for more information on the `record` command.

## Global Context

### Global Options

Pay attention to the global options, as they have changed over time and have a large impact on the performance of the framework. Many of the online tutorials regarding Recon-ng are outdated and misrepresent the purpose of global options as they stand now. Global options are the options that are available at the global context of the framework and have a global effect on how the framework operates. Global options such as "VERBOSITY" and "PROXY" drastically change how the modules present feedback and make web requests. Explore and understand the global options before diving into the modules.

### Workspaces

Workspaces help users to conduct multiple simultaneous engagements without having to repeatedly configure global options or databases. All of the information for each workspace is stored in its own directory underneath the "\~/.recon-ng/workspaces/" folder. Each workspace consists of its own instance of the Recon-ng database, a configuration file for the storage of configuration options, reports from reporting modules, and any loot that is gathered from other modules. To create a new workspace, use the `workspaces` command, `workspaces add <name>`. Loading an existing workspace is just as easy, `workspaces select <name>`. To view a list of available workspaces, see the `workspaces list` command. To delete a workspace, use the `workspaces delete` command, `workspaces delete <name>`. Workspaces can also be created or loaded at runtime by invoking the `-w <workspace>` argument when executing Recon-ng, `./recon-ng -w practisec`.

### Module Searching

The `marketplace list` and `modules list` subcommands provide the capability to search the names of all available/installed modules and present the matches to the user. The `list` subcommand can be very helpful in determining what to do next with the information that has been harvested, or identifying what is required to get the desired information. The "recon" branch of the module tree follows the following path structure: `recon/<input table>-<output table>/<module>`. This provides simplicity in determining what module is available for the action the user wants to take next. To see all of the modules which accept a domain as input, provide the input table name "domains" followed by a dash: `<marketplace|modules> list domains-`. To see all of the modules which result in harvested hosts, provide the output table name "hosts" preceded by a dash: `<marketplace|modules> list -hosts`.

### Database Snapshots

Backing up data at important points during the reconnaissance process helps to prevent the loss or corruption of data due to unexpected resource behavior. The `snapshots` command gives users the ability to backup and restore snapshots of the database. Use `help snapshots` for more information on the `snapshots` command.

## Module Context

### Restricted Context

After loading a module, the context of the framework changes, and a new set of commands and options are available. These commands and options are unique to the module. Use the `help` and `show` commands to gain familiarity with the framework and available commands and options at the global and module contexts.

### Module Details

The `show info` and `show source` subcommands are particularly helpful ways to discover the capabilities of the framework. The `show info` command will return detailed information about the loaded module, and the `show source` command will display its source code. Spend some time exploring modules with the `show info` and `show source` commands to get a sense for how information flows through the framework.

### Data Sources

Each module has a "SOURCE" option which determines the seed data (module input). The "SOURCE" option provides flexibility in what the user can provide to modules as input. The "SOURCE" option allows users to select "default" (seed data from the database as determined by the module developer), a single entry as a string, a path to a file, or a custom SQL query. The framework will detect the source and provide it as input to the module. The `show inputs` command will list all of the expected inputs for the current configuration. Use the `show inputs` command to ensure the "SOURCE" option configuration is providing the expected inputs. Changing the "SOURCE" option of a module does not affect how the module handles the resulting information.

