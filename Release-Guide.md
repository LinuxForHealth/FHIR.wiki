# Bintray
The IBM FHIR Server's packages are posted to [BinTray](https://bintray.com/beta/#/ibm-watson-health/ibm-fhir-server-releases?tab=packages).  Each package is manually registered as a package.  That means you need to manually add a package via the UI for any new modules that were added to the project.

The packages are automatically uploaded to BinTray using a token stored as a [Repository Secret](https://github.com/IBM/FHIR/settings/secrets). 

Please note as of 2021-MAY-01, JCenter is [shutting down BinTray](https://jfrog.com/blog/into-the-sunset-bintray-jcenter-gocenter-and-chartcenter/). The libraries, as of that date, are no longer available on BinTray.  Please download the [release-repo-4.3.3.zip](https://github.com/IBM/FHIR/releases/download/4.3.3/release-repository-4.3.3.zip) to cache your repository locally. 

***

# **Checklist**
## BinTray
- Are all the new projects registered as packages?
  - Check for any pull requests or issues with the label ["new-module"](https://github.com/IBM/FHIR/issues?q=label%3Anew-module)
  - Think about whether there might be a new module that was not labeled (and encourage the author to use the label)

## Build
- In `build/docker/download-schema-jar.sh`, make sure `SCHEMA_VERSION` is set to the previous release. This will ensure that the migration is tested from the previous schema version.

If you have added a new Implementation Guide (`fhir-ig-*`), ensure the following steps were performed:
- update `build/release/build.sh` and `fhir-validation/pom.xml` with the latest implementation guide maven profile to support custom validation assembly builds
- update `fhir-validation/src/main/assembly/README.txt` to indicate the version of the new implementation guide
- update `docs/src/pages/guides/FHIRValidationGuide.md` to advertise our pre-packaged support for this new IG 

When ready, check out the *master* branch and run the following:
```sh
git tag [major].[minor].[patch]
git push --tags
```

This will kickoff the following workflows in github actions:
- Build and Release
- Javadocs Build for Site

Monitor the actions for success (usually over an hour).

## BinTray
- Ensure that all artifacts (jars, sources jars, test jars, poms, and zips) were uploaded with success
- Publish them
- Please note as of 2021-MAY-01, JCenter is [shutting down BinTray](https://jfrog.com/blog/into-the-sunset-bintray-jcenter-gocenter-and-chartcenter/). The libraries, as of that date, are no longer available on BinTray.  Please download the [release-repo-4.3.3.zip](https://github.com/IBM/FHIR/releases/download/4.3.3/release-repository-4.3.3.zip) to cache your repository locally. 

## DockerHub
- Ensure the latest images are now listed:
  - https://hub.docker.com/r/ibmcom/ibm-fhir-server/tags
  - https://hub.docker.com/r/ibmcom/ibm-fhir-schematool/tags

## Website
- Confirm the Javadocs are Posted
- Confirm the Site is updated with relevant details

## Security 
- Generate a PR with a minor change to an MD file, and label it `ci-skip` and `security`
- Let the Security Scan Run 
- Once complete... 
- Check the AppScan Report - https://cloud.appscan.com/AsoCUI/serviceui/main/myapps/oneapp/c4658cf4-e742-4410-99d4-d1c4084b856e/
- Check the Latest Dockle and Trivy Report

## Release
- Review and summarize the Release description at https://github.com/IBM/FHIR/releases
  - Especially check the version tag (e.g. `YOUR_VERSION_HERE` in the template below) on all the downloads in the "Using the release" section
  - Be sure to note any issues or PRs that have a corresponding ["schema-change" label](https://github.com/IBM/FHIR/issues?q=label%3Aschema-change)
- Download the artifacts from bintray and upload them to the GitHub Release
  - `fhir-server-distribution.zip` from the CI build artifacts
  - `fhir-persistence-schema-*-cli.jar` from https://bintray.com/beta/#/ibm-watson-health/ibm-fhir-server-releases/fhir-persistence-schema
  - `fhir-swagger-generator-*-cli.jar` from https://bintray.com/beta/#/ibm-watson-health/ibm-fhir-server-releases/fhir-swagger-generator
  - `fhir-bucket-*-cli.jar` from https://bintray.com/beta/#/ibm-watson-health/ibm-fhir-server-releases/fhir-bucket
  - `fhir-path-*-cli.jar` from https://bintray.com/beta/#/ibm-watson-health/ibm-fhir-server-releases/fhir-path
  - `fhir-validation-distribution.zip` from https://bintray.com/beta/#/ibm-watson-health/ibm-fhir-server-releases/fhir-validation
  - NOTE 1: the bintray files tab is SLOW; open all three in different tabs and then give them a minute to load
  - NOTE 2: I usually add these files to the `featured downloads` section in bintray while I'm at it

The `fhir-server-distribution.zip` that is archived on the github release action is double zipped, so when you upload the release you MUST first unzip so there is a single zip.  This is a workaround for https://github.com/actions/upload-artifact/issues/3 and https://github.com/actions/upload-artifact/issues/14

## Communication
- Announce on Zulip at https://chat.fhir.org/#narrow/stream/212434-ibm/topic/releases
- Announce on Slack at #ibm-fhir

## Draft the next release
- Update `build/docker/download-schema-jar.sh` to set `SCHEMA_VERSION` the version that you just released. This will ensure that the migration is tested from the previous schema version.
- Increment the patch version in all the pom.xml files. We may chose to bump the major or minor version numbers later, but for now just do the patch. Eventually, we'd like to version each module independently and this step will go away.
```
PREVIOUS=4.3.1-SNAPSHOT
NEXT=4.3.2-SNAPSHOT
find . -iname pom.xml -not -path '**/target/*' -exec sed -i '' s/${PREVIOUS}/${NEXT}/g {} +
```
- Create a draft release for the next release, using the following template which is based on https://keepachangelog.com/en/1.0.0/, replacing `YOUR_VERSION_HERE` with the version tag you expect to use (e.g. bumping the patch number from the release you just made).

```
This version of the IBM FHIR Server supports HL7 FHIR Specification version [v4.0.1](https://www.hl7.org/fhir/r4/index.html).  

This release focuses on fixing bugs and implementing ...


### Added
- 

### Changed
-

### Deprecated
-

### Removed
-

### Fixed
-

### Security
-

<a id="YOUR_VERSION_HERE-migration-considerations"/>

## Migration Considerations
To migrate from a prior version of the IBM FHIR Server to version YOUR_VERSION_HERE:
1. Analyze configuration changes and prepare for the upgrade
   * SUMMARY OF FHIR-SERVER-CONFIG CHANGES FOR THE RELEASE
   * SUMMARY OF LIBERTY SERVER.XML CHANGES FOR THE RELEASE
2. Stop the server (or otherwise prevent write requests).
3. Perform a database back up.
4. Run the [fhir-persistence-schema-YOUR_VERSION_HERE-cli.jar --update-schema](https://github.com/IBM/FHIR/tree/main/fhir-persistence-schema#deploy-new-schema) command.  If using a non-admin user (recommended), also perform the [--grant-to](https://github.com/IBM/FHIR/tree/master/fhir-persistence-schema#grant-privileges-to-data-access-user-db2-only) action.  Note: it is no longer necessary to separately invoke `--refresh-tenants`.
6. Deploy the new server.
7. IF NEEDED Perform [re-indexing](https://ibm.github.io/FHIR/guides/FHIRSearchConfiguration#2-re-index).
   * SUMMARY OF REINDEX NEEDS FOR THE RELEASE

Special considerations for upgrading to YOUR_VERSION_HERE:
* SUMMARY OF SPECIAL CONSIDERATIONS FOR THIS RELEASE

## Using the Release
Run or extend the Docker image from https://hub.docker.com/r/ibmcom/ibm-fhir-server or download [fhir-server-distribution.zip](https://github.com/IBM/FHIR/releases/download/YOUR_VERSION_HERE/fhir-server-distribution.zip) and install as described at https://ibm.github.io/FHIR/guides/FHIRServerUsersGuide.

Executable jar files for the fhir-persistence-schema, fhir-swagger-generator, and fhir-bucket projects are also available:
* [fhir-persistence-schema-YOUR_VERSION_HERE-cli.jar](https://github.com/IBM/FHIR/releases/download/YOUR_VERSION_HERE/fhir-persistence-schema-YOUR_VERSION_HERE-cli.jar)
* [fhir-swagger-generator-YOUR_VERSION_HERE-cli.jar](https://github.com/IBM/FHIR/releases/download/YOUR_VERSION_HERE/fhir-swagger-generator-YOUR_VERSION_HERE-cli.jar)
* [fhir-bucket-YOUR_VERSION_HERE-cli.jar](https://github.com/IBM/FHIR/releases/download/YOUR_VERSION_HERE/fhir-bucket-YOUR_VERSION_HERE-cli.jar)

Usage is documented in the corresponding README files:
* https://github.com/IBM/FHIR/tree/master/fhir-persistence-schema
* https://github.com/IBM/FHIR/tree/master/fhir-swagger-generator
* https://github.com/IBM/FHIR/tree/master/fhir-bucket


For Maven users, all project binaries are posted to BinTray with a version of `YOUR_VERSION_HERE`.
```