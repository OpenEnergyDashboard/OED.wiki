The project is organized into a number of subdirectories. The primary division is among:

* Metadata, configs, and deployment information
* Frontend code
* Backend code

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