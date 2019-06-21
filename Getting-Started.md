## Installation - Kali Linux

* Install Recon-ng
    * `apt-get update && apt-get install recon-ng`

## Installation - Source

* Clone the Recon-ng repository.
    * `git clone https://github.com/lanmaster53/recon-ng.git`
* Change into the Recon-ng directory.
    * `cd recon-ng`
* Install dependencies.
    * `pip install -r REQUIREMENTS`
* Launch Recon-ng.
    * `./recon-ng`
* Use the "-h" switch for information on runtime options.
    * `./recon-ng -h`
* Read the [Features page](Features) to familiarize yourself with the interface.

## Dependencies

All 3rd party dependencies must be installed prior to use. The above guidance only installs dependencies for the framework core. Modules may have additional dependencies that must be met. Due to the open nature of the marketplace, module dependencies are not installed by the framework. While modules are reviewed prior to acceptance into the marketplace, users are responsible for anything that happens as a result of installing and using the modules and their dependencies. See the [Module Marketplace section](Features#Module-Marketplace) of the Features page for more information.

## Migrating Keys

Keys used by the framework are stored in an independent SQLite3 database at "\~/.recon-ng/keys.db". When installing a new instance of Recon-ng on the same machine, no migration is necessary. The new Recon-ng instance will recognize and use the existing key database. However, in order to access the key database on another system, the key database must me manually moved to the same location on the new machine, where it can be recognized and used by any instance of Recon-ng running there.

## Help

Recon-ng has an official Slack workspace. For additional help, information, or general discussion about the framework, join by completing the self-registration form at https://goo.gl/forms/IJrxxWpglWu0Eyzl2.
