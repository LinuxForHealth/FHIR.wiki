* [Prereqs](#prereqs)
  * [Java 8](#java-8-or-above)
  * [Maven](#maven) 
* [Build the code](#build-the-code)
* [Import to your IDE / editor of choice](#import-to-your-ide--editor-of-choice)
* [Importing to Eclipse](#importing-to-eclipse)
* [Running from Eclipse](#running-from-eclipse)
* [Installing the server](#installing-the-server)
* [Running the end-to-end tests from eclipse](#running-the-end-to-end-tests-from-eclipse)

## Prereqs
### Java 8 (or above)
The Watson Health FHIR Server has been tested with OpenJDK 8, OpenJDK 11, and the IBM SDK, Java Technology Edition, Version 8. To install Java on your system, we recommend downloading and installing Java 8 from https://adoptopenjdk.net/.

### Maven
The Watson Health FHIR Server is a multi-module Maven project. Any recent version should work.

## Build the code
Execute the following from the root of the project: `mvn clean install -f fhir-parent/pom.xml`

## Import to your IDE / editor of choice
Most of the core team is using Eclipse, but feel free to use anything you want.

### Importing to Eclipse
If you use Eclipse, we recommend starting with the [Eclipse IDE for Enterprise Java Developers](https://www.eclipse.org/downloads/packages/release/2019-06/r/eclipse-ide-enterprise-java-developers) and installing with the following plugins:
* [TestNG](https://testng.org/doc/eclipse.html)
* [IBM Liberty Developer Tools](https://marketplace.eclipse.org/content/ibm-liberty-developer-tools)

Once installed, navigate to Preferences and make the following changes:
1. Maven > Java EE Integration -> uncheck `Enable Java EE configuration`
2. Validation -> uncheck the `Build` checkbox next to `JSON Syntax Validator`, `JSON Validator`, `Open API 3.0 Validator`, and `XML Validator`

The former will prevent eclipse from generating needless "EAR" projects for each maven module.
The latter will speed up workspace builds by avoiding needless validation of sample files. Manual validation can still be performed by right-clicking a file and choosing `Validate`.

Finally, import the projects as `Existing Maven Projects` and M2Eclipse will configure the projects.

## Running from Eclipse
To run the Watson Health FHIR Server from Eclipse you must first install a Liberty Server. Due to special packaging requirements of the FHIR persistence layer, its simplest to "install" the FHIR Server to a local directory first, then Define a Server in eclipse and point it at the install location.

### Installing the server
After building the project, navigate to `fhir-install/target`, unzip `fhir-server-distribution.zip`, and enter the directory; then

1. Execute `./install.sh` or `install.bat` depending on your platform. This will install OpenLiberty with a single server named "fhir-server".
2. From eclipse, create a New Server, select IBM/Liberty Server, `Choose an existing installation`, and point it at the server you just installed.

### Running the server
Once configured, you can start and stop the server from the Servers view.

## Running the end-to-end tests from eclipse
Navigate to `fhir-server-test/src/test/java`, right-click `testng.xml`, and Run As a TestNG Suite