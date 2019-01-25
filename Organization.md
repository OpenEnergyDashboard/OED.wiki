The project is organized into a number of subdirectories. The primary division is among:

* Metadata, configs, and deployment information
* Frontend code
* Backend code
* Common code
* Deployment and Analysis Scripts

## Metadata

In the root directory, we have several metadata files. These are further organized by technology or purpose.

### For Humans

* **README.md** is an overview of the project, displayed on the GitHub front page for the project.
* **USAGE.md** describes how to install, configure, and use the project from a sysadmin's point of view.
* **License.txt** describes the legal aspect of the project. OED is licensed under the [Mozilla Public Licese version 2.0](https://www.mozilla.org/en-US/MPL/2.0/).

### For Development Tools

* **.editorconfig** conveys some of our basic style rules to most common code editors.
* **.gitignore** informs the Git Version Control System about files that it should not track.
* **.gitattributes** informs Git about how to properly show diffs for our files.
* **.travis.yml** configures the Travis Continuous Integration service.
* **tslint.json** configures the TSLint code quality tool and style checker

### For Code Transformers
* **.babelrc** configures the Babel JavaScript compiler
* **tsconfig.json** configures the TypeScript compiler
* **webpack.js** configures the WebPack JavaScript uglifier, optimizer, and packer

### For Dependency Management Tools

* **.npmrc** specifies default dependency management behavior for the Node.js Package Manager
* **package.json** specifies direct dependencies and some package metadata
* **package-lock.json** specifies working direct and transitive dependencies used on the last build committed
* **Dockerfile** specifies how to build the web container, which runs the OED web app
* the **database** directory contains everything needed to build the database Docker container
* **.dockerignore** tells the Docker containerization engine which files to ignore
* **docker-compose.yml** specifies how to collect the database and web Docker containers together into a working deployment

## Frontend Code

All frontend code is stored in `src/client`. This is the code that actually runs in the user's web browser. See the [technologies](../Technologies) page for a diagram showing how this code is transpiled and minified prior to delivery.

This code is contained in several directories:
* **components** are the React.js components which generate HTML that is displayed on the page. Components can be combined and composed to create the UI that is displayed to the user.
* **containers** connect the React.js components to the application state (managed by Redux) through props and dispatched actions.
* **actions** are the messages that components send to reducers to change the application state.
* **reducers** accept messages sent by components and change the global application state accordingly.
* **types** define the datatypes used throughout the frontend.

## Backend Code

All backend code is stored in `src/server`, except for the executable server, which is `src/bin/www`.

Beneath that, there are several folders:
* **routes** contains functions defining the actual URLs that the server provides, which is how the frontend interacts with the server.
* **models** contains classes which connect JavaScript code to the database so that routes can actually interact with data.
* **SQL** contains the database queries used by models to talk to the PostgreSQL database.
* **services** contains scripts used by developers and administrators to modify the data in ways that are inaccessible through the web interface.
* **migrations** contains SQL files that are used to upgrade between database versions. 

## Common Code

All common code is stored in `src/common`. This code defines data types which are in shared use between the client and the server.

## Scripts

Scripts are stored in `src/scripts`.

The scripts are as follows:

* **checkHeader.sh** verifies that all source files have the MPLv2 legal header. It is run in CI.
* **checkTypescript.sh** verifies that there are no untyped JavaScript files in the client tree. It is run in CI.
* **devstart.sh** starts both the webserver and Webpack, in dev mode (watches files and shows interactive
* **installOED.sh** sets up OED, either for development for production, creating the database schema and installing dependencies
* **oed.service** is a sample [systemd](https://www.freedesktop.org/wiki/Software/systemd/) unit file which allows Linux system administrators to start OED on startup.
* **updateMamacMetersOEDCron.bash** is a script meant to be run at regular intervals (for instance, with cron) which updates Mamac-brand pull-type meters.
* **updateOED.sh** To be run after pulling the latest version from Git. Grabs new dependencies and migrates the database.