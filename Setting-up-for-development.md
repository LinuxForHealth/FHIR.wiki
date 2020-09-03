* [Prereqs](#prereqs)
  * [Java 8](#java-8-or-above)
  * [Maven](#maven) 
  * [Git Tools](#git-tools) 
  * [Docker](#docker) _Optional_
  * [Eclipse](#eclipse) _Optional_
* [Build the code](#build-the-code)
* [Importing to Eclipse](#importing-to-eclipse)
* [Running from Eclipse](#running-from-eclipse)
* [Installing the server](#installing-the-server)
* [Running the end-to-end tests from Eclipse](#running-the-end-to-end-tests-from-eclipse)

## Prereqs
### Java 8 (or above)
The IBM FHIR Server has been tested with OpenJDK 8, OpenJDK 11, and the IBM SDK, Java Technology Edition, Version 8. To install Java on your system, we recommend downloading and installing Java 11 OpenJ9 from [https://adoptopenjdk.net](https://adoptopenjdk.net/?variant=openjdk11&jvmVariant=openj9).

### Maven
The IBM FHIR Server is a multi-module Maven project. Any recent version of Maven should work, the team uses 3.6.3. Download from the [Maven download site](https://maven.apache.org/download.cgi).

### Git Tools
To download this repository or a fork, you should have Git Tools installed.  Download and install from [git-scm](https://git-scm.com/downloads).

## Docker
Optional: If you intend to use IBM FHIR Server in a docker container or build the docker image.  It's recommended you install [Docker Desktop](https://www.docker.com/products/docker-desktop).

## Eclipse
Optional: If you want or do use Eclipse. 

**Note**: do not attempt to mix the Liberty Developer Tools with Spring Boot tools - they appear to conflict.

Download [Eclipse IDE for Enterprise Java Developers](https://www.eclipse.org/downloads/packages/release/2020-06/r/eclipse-ide-enterprise-java-developers) and install the following plugins:

* [**TestNG**](https://testng.org/doc/eclipse.html) or on TestNG On BinTray [UpdateSite](https://dl.bintray.com/testng-team/testng-eclipse/). Note as of this writing, you won't be able to use the Eclipse Marketplace to install TestNG, so instead use 'Help > Install New Software' for location 'https://dl.bintray.com/testng-team/testng-eclipse/', and install all items.
* [**IBM Liberty Developer Tools**](https://marketplace.eclipse.org/content/ibm-liberty-developer-tools). This can be installed via the Marketplace. 
* [**Checkstyle configuration plugin for M2Eclipse**](http://m2e-code-quality.github.io/m2e-code-quality/site/latest/), using use 'Help > Install New Software'. (also possible to install from 'Discover m2e connectors' dialog during project import)
* [**Style Guide**](https://github.com/IBM/FHIR/wiki/Style-Guide), remember to import the formatting and code style templates linked at the bottom of the Style-Guide. Also, be sure to configure 'General > Editors > Text Editors' with 'Insert spaces for tabs' (4 spaces). You will need to import the Style Guide for each unique workspace.

Once installed, navigate to Preferences and make the following changes:
1. Validation -> uncheck the `Build` checkbox next to `JSON Syntax Validator`, `JSON Validator`, `Open API 3.0 Validator`, and `XML Validator`.

    This step speeds up workspace builds by avoiding needless validation of sample files. Manual validation can still be performed by right-clicking a file and choosing `Validate`.

You are now ready to build the code, setup OpenLiberty and import the projects.

## Build the code
Git fork and clone the IBM FHIR Server repository following the [GitHub Standard Fork & Pull Request Workflow](https://gist.github.com/Chaser324/ce0505fbed06b947d962).  For instance, `git clone git@github.com:<myuser>/FHIR.git` where `<myuser>` is your GitHub user or GitHub organization.

Once cloned locally, execute the following from the root of the repository: 

1. `mvn clean install -f fhir-examples`

The *fhir-examples* project contains every FHIR R4 spec examples, some FHIR Profile examples along with additional examples that we generate for our tests. Since it rarely changes, we kept it out of the main build for now.

2. `mvn clean install -f fhir-parent`

This command invoke the IBM FHIR Server build with all of the tests. If you want to skip the tests, add ` -DskipTests`.

After the build completes, you can navigate `fhir-install/target` to find the zip installable. 

3. Optionally, once the build completes, you can build a docker image from the installable by running: 
`docker build fhir-install`.

## Import to your IDE / editor of choice
The team is using Eclipse; feel free to use anything you want.

### Importing to Eclipse


2. Import the projects as `Existing Maven Projects` and M2Eclipse will configure the projects. (import all projects)

Note: (1) there is a [Liberty Tools issue](https://github.com/OpenLiberty/open-liberty-tools/issues/349) which leads to the automatic creation of extraneous EAR projects for each project used in a webapp. These projects are only generated a single time and should be deleted from your system (delete all EAR projects). 

Note: (2) if you import fhir-tools, you may be prompted to fix the m2e connector for maven-plugin-plugin. The error details are: `Plugin execution not covered by lifecycle configuration: org.apache.maven.plugins:maven-plugin-plugin:3.6.0:descriptor (execution: mojo-descriptor, phase: process-classes)`

In this case, it is recommended you 'Setup Maven plugin connectors', and click Finish. 

Note: (3) If you are prompted to install the m2e connector for Checkstyle Plugin, please do install and setup. `Plugin execution not covered by lifecycle configuration: org.apache.maven.plugins:maven-checkstyle-plugin:3.1.0:check (execution: default, phase: validate)`

## Running from Eclipse
To run the IBM FHIR Server from Eclipse you must first install a Liberty Server. Due to special packaging requirements of the FHIR persistence layer, its simplest to "install" the Server to a local directory first, then Define a Server in eclipse and point it at the install location.

### Installing the server
After building the project, navigate to `fhir-install/target`, unzip `fhir-server-distribution.zip`, and enter the directory; then

1. From a terminal, execute `./install.sh` or `install.bat` depending on your platform. This will install OpenLiberty with a single server named "fhir-server".
2. Once done installing, navigate to `servers/fhir-server/apps` and delete the apps contained in the folders.  We're going to replace them with the apps from Eclipse.
3. From eclipse, create a New Server, select IBM/Liberty Server, `Choose an existing installation`, and point it at the server you just installed.
4. From eclipse, copy the folders `tenant1` and `tenant2` from `fhir-server/liberty-config-tenants` to `Liberty Runtime/servers/fhir-server/config`. After the copy you should have three folders there: `default`, `tenant1` and `tenant2`. (if the server is running, you will need to stop and re-start it)
5. From eclipse, copy `fhir-operation/target/fhir-operation-4.0.1-SNAPSHOT-tests.jar` to `Liberty Runtime/servers/fhir-server/userlib/`. (if the server is running, you will need to stop and re-start it) Note, 4.0.1-SNAPSHOT was the latest at time of writing. 

### Running the server
Once configured, you can start and stop the server from the Servers view.

## Running the end-to-end tests from Eclipse
With a running server on localhost:9443, navigate to `fhir-server-test/src/test/java`, right-click `testng.xml`, and Run As a TestNG Suite.

Alternative endpoints and client settings can be configured at `fhir-server-test/src/test/resources/test.properties`.


###
FHIR® is the registered trademark of HL7 and is used with the permission of HL7.