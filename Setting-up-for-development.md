* [Prereqs](#prereqs)
  * [Java 8](#java-8-or-above)
  * [Maven](#maven) 
* [Build the code](#build-the-code)
* [Importing to Eclipse](#importing-to-eclipse)
* [Running from Eclipse](#running-from-eclipse)
* [Installing the server](#installing-the-server)
* [Running the end-to-end tests from Eclipse](#running-the-end-to-end-tests-from-eclipse)

## Prereqs
### Java 8 (or above)
The IBM Server for HL7 FHIR has been tested with OpenJDK 8, OpenJDK 11, and the IBM SDK, Java Technology Edition, Version 8. To install Java on your system, we recommend downloading and installing Java 8 from https://adoptopenjdk.net/.

### Maven
The IBM Server for HL7 FHIR is a multi-module Maven project. Any recent version should work.

## Build the code
Git clone and execute the following from the root of the project: 

1. `mvn clean install -f fhir-examples/pom.xml`

This project contains every FHIR R4 example from the spec along with additional sample we generate for our tests. Since it rarely changes, we kept it out of the main build for now. In the near future we'll have the build artifact available from some repository and this step can go away.

2. `mvn clean install -f fhir-parent/pom.xml`

This project will invoke the FHIR Server build. After the build, a zip installable will be available under `fhir-install/target`.  Alternatively, you can build a docker image from the installable by running `Docker build .` from `fhir-install`.

## Import to your IDE / editor of choice
Most of the core team is using Eclipse, but feel free to use anything you want.

### Importing to Eclipse
If you use Eclipse, we recommend starting with the [Eclipse IDE for Enterprise Java Developers](https://www.eclipse.org/downloads/packages/release/2019-06/r/eclipse-ide-enterprise-java-developers) and installing the following plugins:
* [TestNG](https://testng.org/doc/eclipse.html)
* [IBM Liberty Developer Tools](https://marketplace.eclipse.org/content/ibm-liberty-developer-tools)

Once installed, navigate to Preferences and make the following changes:
1. Validation -> uncheck the `Build` checkbox next to `JSON Syntax Validator`, `JSON Validator`, `Open API 3.0 Validator`, and `XML Validator`.

    This will speed up workspace builds by avoiding needless validation of sample files. Manual validation can still be performed by right-clicking a file and choosing `Validate`.

2. Import the projects as `Existing Maven Projects` and M2Eclipse will configure the projects.

Note: to work around [an issue](https://github.com/OpenLiberty/open-liberty-tools/issues/349) where the Import generates many extraneous EAR projects, we've disabled the m2e "WTP" activation via the pom.xml in fhir-parent.  As a consequence, you will need to manually add the "Dynamic Web Project" facet to the following projects in order to deploy the server from within Eclipse:
* fhir-server-webapp
* fhir-bulkimportexport-webapp

Unfortunately, this may still generate fhir-server-webappEAR and fhir-bulkimportexport-webappEAR projects, but these are safe to delete. For information on how to add the facet, please see [Eclipse help](https://help.eclipse.org/2019-09/index.jsp?topic=%2Forg.eclipse.jst.j2ee.doc.user%2Ftopics%2Ftaddingfacet.html).

## Running from Eclipse
To run the IBM Server for HL7 FHIR from Eclipse you must first install a Liberty Server. Due to special packaging requirements of the FHIR persistence layer, its simplest to "install" the Server to a local directory first, then Define a Server in eclipse and point it at the install location.

### Installing the server
After building the project, navigate to `fhir-install/target`, unzip `fhir-server-distribution.zip`, and enter the directory; then

1. From a terminal, execute `./install.sh` or `install.bat` depending on your platform. This will install OpenLiberty with a single server named "fhir-server".
2. From eclipse, create a New Server, select IBM/Liberty Server, `Choose an existing installation`, and point it at the server you just installed.

### Running the server
Once configured, you can start and stop the server from the Servers view.

## Running the end-to-end tests from Eclipse
Navigate to `fhir-server-test/src/test/java`, right-click `testng.xml`, and Run As a TestNG Suite