* [Prereqs](#prereqs)
  * [Java 11](#java-11)
  * [Maven](#maven) 
  * [Git Tools](#git-tools) 
  * [Docker](#docker) _Optional_
  * [Eclipse](#eclipse) _Optional_
* [Build the code](#build-the-code)
* [Running with the Liberty Maven Plugin](#running-with-the-liberty-maven-plugin)
* [Importing to Eclipse](#importing-to-eclipse)
* [Running from Eclipse](#running-from-eclipse)
* [Installing the server](#installing-the-server)
* [Running the end-to-end tests from Eclipse](#running-the-end-to-end-tests-from-eclipse)
* [Rancher Desktop](#rancher-desktop) _Optional_

## Prereqs
### Java 11
The IBM FHIR Server requires Java 11 and has been tested with OpenJDK 11. To install Java on your system, we recommend downloading and installing OpenJDK 11 from [https://adoptium.net](https://adoptium.net/?variant=openjdk11).

### Maven
The IBM FHIR Server is a multi-module Maven project. Any recent version of Maven should work. Download from the [Maven download site](https://maven.apache.org/download.cgi).

### Git Tools
To download this repository or a fork, you should have Git Tools installed.  Download and install from [git-scm](https://git-scm.com/downloads).

### Docker
Optional: If you intend to use IBM FHIR Server in a docker container or build the docker image.  It's recommended you install [Docker Desktop](https://www.docker.com/products/docker-desktop).

### Eclipse
Optional: Other IDEs / code editors may work for you, but most of the maintainers use Eclipse.

**Note**: do not attempt to mix the Liberty Developer Tools with Spring Boot tools - they appear to conflict.

Download [Eclipse IDE for Enterprise Java and Web Developers](https://www.eclipse.org/downloads/packages/release/2021-12/r) and install the following plugins:

* [**TestNG**](https://testng.org/doc/eclipse.html) - Use 'Help > Install New Software', Enter into the Work with field, the following [https://testng.org/testng-eclipse-update-site](https://testng.org/testng-eclipse-update-site/), and install all items.
* [**IBM Liberty Developer Tools**](https://marketplace.eclipse.org/content/ibm-liberty-developer-tools). This can be installed via the Marketplace. **Note**: there is a [bad bug](https://github.com/OpenLiberty/open-liberty-tools/issues/407) which prevents the Liberty Developer Tools from working with eclipse 2020-09 / 2020-12; to mitigate you can use a development build as mentioned at https://github.com/OpenLiberty/open-liberty-tools/issues/407#issuecomment-748338203
* [**Checkstyle configuration plugin for M2Eclipse**](http://m2e-code-quality.github.io/m2e-code-quality/site/latest/), using use 'Help > Install New Software'. Link to [Update Site](https://m2e-code-quality.github.io/m2e-code-quality-p2-site/)

Once installed, navigate to Preferences and make the following changes:
1. Validation -> uncheck the `Build` checkbox next to `JSON Syntax Validator`, `JSON Validator`, `Open API 3.0 Validator`, and `XML Validator`.

    This step speeds up workspace builds by avoiding needless validation of sample files. Manual validation can still be performed by right-clicking a file and choosing `Validate`.

2. Import the Style Guide [**Style Guide**](https://github.com/IBM/FHIR/wiki/Style-Guide), remember to import the formatting. Click Eclipse > Preference. Click on Java > Code Style > Formatter. Import the Style Guide - [TeamRules.xml](https://raw.githubusercontent.com/wiki/IBM/FHIR/TeamRules.xml) You will need to import the Style Guide for each unique Eclipse workspace. 

4. Configure 'General > Editors > Text Editors' with 'Insert spaces for tabs' (4 spaces). 

5. Import the Code Template Click Eclipse > Preference. Click on Java > Code Style > Code Template. Import the Template - [Template.xml](https://raw.githubusercontent.com/wiki/IBM/FHIR/codetemplates.xml) 

You are now ready to build the code, setup Open Liberty and import the projects.

## Build the code
Git fork and clone the IBM FHIR Server repository following the [GitHub Standard Fork & Pull Request Workflow](https://gist.github.com/Chaser324/ce0505fbed06b947d962).  For instance, `git clone git@github.com:<myuser>/FHIR.git` where `<myuser>` is your GitHub user or GitHub organization.

Once cloned locally, execute the following from the root of the repository: 

1. `mvn clean install -f fhir-examples`

The *fhir-examples* project contains:
* examples from the HL7 FHIR specification
* `minimal`, `complete-absent`, and `complete-mock` examples generated from fhir-examples-generator

Since it rarely changes, we keep it out of the main build.

2. `mvn clean install -f fhir-parent`

This command invokes the IBM FHIR Server build with all of the tests. If you want to skip the tests, add ` -DskipTests`.

After the build completes, `fhir-install/target` will contain the zip installable. 

3. Optionally, once the build completes, you can build a docker image from the installable by running: 
`docker build fhir-install`.

## Running with the Liberty Maven Plugin
The [Liberty Maven Plugin](https://github.com/OpenLiberty/ci.maven) provides a quick and easy way to run Liberty-based applications like the IBM FHIR Server from Maven.

To run the server in Liberty's [dev mode](https://openliberty.io/docs/latest/development-mode.html), perform the following steps.

### Bootstrap the database
For Mac OSX / Linux environments, execute the `build/derby-bootstrap.sh` shell script to generate a derby database at the root of the project:
```sh
build/derby-bootstrap.sh
```

On Windows, you can manually run the fhir-persistence-schema commands from this script or create your own wrapper script.

### Start the server
To start the server in dev mode, execute the following from the root of the project:
```sh
mvn liberty:dev -f fhir-server-webapp
```


You can confirm that the server is healthy (i.e. running, responding to requests, and able to connect to the database) via curl:
```
curl -k -i -u 'fhiruser:change-password' 'https://localhost:9443/fhir-server/api/v4/$healthcheck' 
```

## Import to your IDE / editor of choice
The IBM FHIR Server team is using Eclipse; feel free to use anything you want while honoring the Style Guide and Code Template.

### Importing to Eclipse

1. Import the Projects - File > Import > Maven > `Existing Maven Projects` and M2Eclipse configures the projects. (import all projects from the repository).

2. Delete the extraneous EAR projects for each project used in the FHIR server webapps. There is a [Liberty Tools issue](https://github.com/OpenLiberty/open-liberty-tools/issues/349) which leads to the automatic creation of extraneous. These projects are only generated a single time and should be deleted from your system (delete all EAR projects). Note, these may not appear until you add the war files to the Open Liberty server in Eclipse.

3. If you import fhir-tools, you may be prompted to fix the m2e connector for maven-plugin-plugin. The error details are: `Plugin execution not covered by lifecycle configuration: org.apache.maven.plugins:maven-plugin-plugin:3.6.0:descriptor (execution: mojo-descriptor, phase: process-classes)`
* In this case, it is recommended you 'Setup Maven plugin connectors', and click Finish. 

4. If you are prompted to install the m2e connector for Checkstyle Plugin, please do install and setup. `Plugin execution not covered by lifecycle configuration: org.apache.maven.plugins:maven-checkstyle-plugin:3.1.0:check (execution: default, phase: validate)`

## Running from Eclipse
To run the IBM FHIR Server from Eclipse you must first install a Liberty Server. Due to special packaging requirements of the FHIR persistence layer, its simplest to "install" the Server to a local directory first, then Define a Server in eclipse and point it at the install location.

### Installing the server
After building the project, navigate to `fhir-install/target`, unzip `fhir-server-distribution.zip`, and enter the directory; then

1. From a terminal, execute `./install.sh <targetDir>` or `install.bat <targetDir>` depending on your platform. This will install OpenLiberty to that location with a single server named "fhir-server".
2. Once done installing, navigate to `<targetDir>/wlp/usr/servers/fhir-server/apps` and delete the apps (`rm -f *.war`) contained in that directory.  We're going to replace them with the apps from Eclipse.
3. From eclipse, create a New Server, select IBM/Liberty Server, `Choose an existing installation`, and point it at the server you just installed - `<targetDir>/wlp`.
4. From eclipse, copy the folders `tenant1` and `tenant2` from `fhir-server/liberty-config-tenants` to `Liberty Runtime/servers/fhir-server/config`. After the copy you should have three folders there: `default`, `tenant1` and `tenant2`. (if the server is running, you will need to stop and re-start it)
5. From eclipse, copy `fhir-operation-test/target/fhir-operation-test-<VERSION>-tests.jar` to `Liberty Runtime/servers/fhir-server/userlib/`, replacing VERSION with the current version. If the server is running, you will need to stop and re-start it.
6. Right-click on the Liberty Server > Add and Remove > Add all the War files to the server. Note, I added without removing the ghosted applications.
7. If needed, update your Liberty server's `server.xml` with the master copy that is under `fhir-server-webapp/src/main/liberty/config`. This is needed if eclipse decides to rewrite the `webApplication` element which can lose our common library reference around [line 67](https://github.com/IBM/FHIR/blob/main/fhir-server-webapp/src/main/liberty/config/server.xml#L67).
8. From Eclipse, navigate to your Liberty server > configDropins > disabled, copy the [database-derby.xml](https://raw.githubusercontent.com/IBM/FHIR/main/fhir-server-webapp/src/main/liberty/config/configDropins/disabled/datasource-derby.xml) into the defaults directory. 
9. Create the derby databases (bootstrapping) by running [https://github.com/IBM/FHIR/blob/main/build/derby-bootstrap.sh](https://github.com/IBM/FHIR/blob/main/build/derby-bootstrap.sh). For example:
    ```
    build/derby-bootstrap.sh ~/path/to/wlp/usr/servers/fhir-server
    ```
    This will use the fhir-persistence-schema cli jar to create derby databases under this directory which align with the locations in the 
    database-derby.xml copied in the previous step.

### Running the server
Once configured, you can start and stop the server from the Servers view.

## Running the end-to-end tests from Eclipse
With a running server on localhost:9443, navigate to `fhir-server-test/src/test/java`, right-click `testng.xml`, and Run As a TestNG Suite.

Alternative endpoints and client settings can be configured at `fhir-server-test/src/test/resources/test.properties`.

## Rancher Desktop
Instead of using Docker you can use `Rancher Desktop` for locally deploying the IBM FHIR Server image.  This was tested with the 1.0.1 version of Rancher Desktop.  The following information is based on having completed the above information and you have a successful local `maven` build of the IBM FHIR Server. 

### Using nerdctl run 
After the installation of Rancher Desktop and supporting utility `nerdctl` you can create the IBM FHIR Server image using `nerdctl`.
In a terminal session:
```
nerdctl build <local-base-directory>/git/FHIR/fhir-install -t ibm-fhir-server:test
```

You can then use `nerdctl` to run the image with a bootstrapped derby DB.
```
nerdctl run -d --name fhirserver -p 9443:9443 -e BOOTSTRAP_DB=true -e FHIR_TRANSACTION_MANAGER_TIMEOUT=120s ibm-fhir-server-:test
```

This will get the image running with a created Derby db.  you can access this FHIR Server locally at this URL `https://localhost:9443/fhir-server/api/v4/metadata`.

### Using kubernetes
You can also use the kubernetes part of Rancher Desktop and `helm` to deploy an image of the FHIR Server using a postgresql database for persistence.
So instead of creating the image in the default namespace you need to build the image into the image namespace for the local cluster.
```
nerdctl -n k8s.io build <local-base-directory>/git/FHIR/fhir-install -t ibm-fhir-server:test
```

You will also need the image for the FHIR Server schema tool.  To build that image create a local script `schema.sh` like the following:
```
#!/usr/bin/env bash

# set some work variables
WORKSPACE=<local-base-directory>/git/FHIR
BUILD_ID=main

cd ${WORKSPACE}/fhir-install/src/main/docker/ibm-fhir-schematool/

# Copy the files over
mkdir -p target/
cp ${WORKSPACE}/fhir-persistence-schema/target/fhir-persistence-schema-*cli.jar target/
cp ${WORKSPACE}/LICENSE target/
# build image into proper name space
nerdctl -n k8s.io build --build-arg FHIR_VERSION=${BUILD_ID} -t ibm-fhir-schematool:latest .

# EOF
```

Then run `schema.sh` script to create the `ibm-fhir-schematool` image into the proper namespace for the local cluster.

Then create a local `values-file.yaml` file that looks like this:
```
image:
  repository: ibm-fhir-server
  tag: test
replicaCount: 1
schemaMigration:
  enabled: false
  image:
    repository: ibm-fhir-schematool
    tag: latest
    pullPolicy: Never
postgresql:
  postgresqlPassword: <your-password-here>
```

After you have created the `ibm-fhir-server` and `ibm-fhir-schematool` images in the correct namespace for the local Rancher Desktop kubernetes cluster you can use our helm charts to deploy the FHIR Server locally.

Issue this helm command to use the IBM FHIR Server helm charts:
`helm repo add alvearie https://alvearie.io/alvearie-helm`

Run following command to make sure the added repo is up to date:
`helm repo update`

Then using the above created `values-file.yaml` you can issue this command to use helm to deploy to the local kubernetes cluster:
```
helm upgrade --install testserver alvearie/ibm-fhir-server -f values-file.yaml --render-subchart-notes --set fhirAdminPassword=$(openssl rand -hex 20)
```

After the helm upgrade is successful, you should be able to view your local cluster up and running
```
> kubectl get all                    
NAME                                              READY   STATUS    RESTARTS   AGE
pod/testserver-postgresql-0                       1/1     Running   0          67m
pod/testserver-ibm-fhir-server-6fc75d5c74-tlk2b   1/1     Running   0          67m

NAME                                     TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/kubernetes                       ClusterIP   10.43.0.1       <none>        443/TCP    46h
service/testserver-postgresql-headless   ClusterIP   None            <none>        5432/TCP   67m
service/testserver-postgresql            ClusterIP   10.43.196.161   <none>        5432/TCP   67m
service/testserver-ibm-fhir-server       ClusterIP   10.43.35.170    <none>        9443/TCP   67m

NAME                                         READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/testserver-ibm-fhir-server   1/1     1            1           67m

NAME                                                    DESIRED   CURRENT   READY   AGE
replicaset.apps/testserver-ibm-fhir-server-6fc75d5c74   1         1         1       67m

NAME                                     READY   AGE
statefulset.apps/testserver-postgresql   1/1     67m
```

To run against your local FHIR Server you can do a port forward to access the server:
```
kubectl port-forward service/testserver-ibm-fhir-server 9443:9443 -n default
```
