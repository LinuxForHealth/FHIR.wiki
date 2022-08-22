# Maven Artifacts
Starting with version 4.7.0, the IBM FHIR Server modules are published at [Maven Central](https://bintray.com/beta/#/ibm-watson-health/ibm-fhir-server-releases?tab=packages).

Previous versions were published to [Bintray](https://bintray.com/beta/#/ibm-watson-health/ibm-fhir-server-releases?tab=packages) and subsequently copied to the corresponding version under https://github.com/IBM/FHIR/releases once we learned that Bintray is being [sunset](https://jfrog.com/blog/into-the-sunset-bintray-jcenter-gocenter-and-chartcenter).

For uninterrupted access to package versions prior to 4.7.0, please download the corresponding release-repo zip from the corresponding release and cache your repository locally. 

***

# **Checklist**
## New modules
- Check for any pull requests or issues with the label ["new-module"](https://github.com/IBM/FHIR/issues?q=label%3Anew-module)
  - Think about whether there might be a new module that was not labeled (and encourage the author to use the label)
  - Should this module be deployed? if not, add a maven.deploy.skip property to the module.

## Build
- In `build/docker/download-schema-jar.sh`, make sure `SCHEMA_VERSION` is set to the previous release. This will ensure that the migration is tested from the previous schema version.

If you have added a new Implementation Guide (`fhir-ig-*`), ensure the following steps were performed:
- update `fhir-validation/pom.xml` with the latest implementation guide maven profile to support custom validation assembly builds
- update `build/release/config/release.json` with the custom profile under the fhir-parent entry
- update `fhir-validation/src/main/assembly/README.txt` to indicate the version of the new implementation guide
- update `docs/src/pages/guides/FHIRValidationGuide.md` to advertise our pre-packaged support for this new IG 

When ready, check out the *main* branch and run the following:

```sh
git tag [major].[minor].[patch]
git push --tags
```

This tag-push kickoffs the following workflows in github actions:

- Build and Release
- Javadocs Build for Site

Monitor the actions for success (usually over an hour).

## Sonatype OSSRH
- Navigate to https://oss.sonatype.org/#stagingRepositories
- Login as the Continuous integration user
- Ensure that all artifacts (jars, sources jars, test jars, poms, and zips) were uploaded to the staging repository with success
- Select the Staging repository and click `Release`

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
  - Note any issues or PRs with the ["deprecation" label](https://github.com/IBM/FHIR/issues?q=label%3Adeprecation+is%3Aclosed+sort%3Aupdated-desc) for the Deprecated section
  - Note any issues or PRs with the ["removal" label](https://github.com/IBM/FHIR/issues?q=label%3Aremoval+is%3Aclosed+sort%3Aupdated-desc) for the Removed section
  - Note any issues or PRs with the ["configuration" label](https://github.com/IBM/FHIR/issues?q=label%3Aconfiguration+is%3Aclosed+sort%3Aupdated-desc) for the Migration Considerations
  - Note any issues or PRs with the ["schema-change" label](https://github.com/IBM/FHIR/issues?q=label%3Aschema-change+is%3Aclosed+sort%3Aupdated-desc) for the Migration Considerations
  - Note any issues or PRs with the ["reindex" label](https://github.com/IBM/FHIR/issues?q=label%3Areindex+is%3Aclosed+sort%3Aupdated-desc) for the Migration Considerations

- Download the artifacts from OSSRH / Maven Central and upload them to the GitHub Release
  - `fhir-install-*.zip` from both https://repo1.maven.org/maven2/com/ibm/fhir/fhir-install and the GitHub [Build and Release](https://github.com/IBM/FHIR/actions/workflows/release.yml) workflow's Artifacts (Previously, fhir-server-distribution.zip)
  - `fhir-persistence-schema-*-cli.jar` from https://repo1.maven.org/maven2/com/ibm/fhir/fhir-persistence-schema
  - `fhir-swagger-generator-*-cli.jar` from https://repo1.maven.org/maven2/com/ibm/fhir/fhir-swagger-generator
  - `fhir-bucket-*-cli.jar` from https://repo1.maven.org/maven2/com/ibm/fhir/fhir-bucket
  - `fhir-path-*-cli.jar` from https://repo1.maven.org/maven2/com/ibm/fhir/fhir-path
  - `fhir-validation-*.zip` from https://repo1.maven.org/maven2/com/ibm/fhir/fhir-validation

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
This version of the LinuxForHealth FHIR Server supports HL7 FHIR Specification versions [4.0.1](https://www.hl7.org/fhir/r4/index.html) and [4.3.0](https://www.hl7.org/fhir/r4b/index.html).  

This release focuses on...

### Added
-

### Changed
- [IF NEEDED]The database schema version is now `SCHEMA_VERSION`
- [IF NEEDED(update the dates)][Dependency updates](https://github.com/LinuxForHealth/FHIR/issues?q=label:dependencies+is:closed+sort:updated-desc+is:merged+updated:2022-PREV_RELEASE_DATE..2022-CURR_RELEASE_DATE)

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
4. Run the [fhir-persistence-schema-YOUR_VERSION_HERE-cli.jar --update-schema](https://github.com/LinuxForHealth/FHIR/tree/main/fhir-persistence-schema#deploy-new-schema-or-update-an-existing-schema) command.  If using a non-admin user (recommended), also perform the [--grant-to](https://github.com/LinuxForHealth/FHIR/tree/main/fhir-persistence-schema#grant-privileges-to-data-access-user) action.
6. Deploy the new server.
7. IF NEEDED Perform [re-indexing](https://linuxforhealth.github.io/FHIR/guides/FHIRSearchConfiguration#2-re-index).
   * SUMMARY OF REINDEX NEEDS FOR THE RELEASE

Special considerations for upgrading to YOUR_VERSION_HERE:
* fhir-persistence-schema: Prior to LinuxForHealth FHIR Server version 5.0.0, the default value for `--db-type` was `db2`. As of version 5.0.0, there is no longer a default value and `--db-type` must be specified every time.

If upgrading from a version prior to PRIOR_VERSION_HERE, be sure to review the applicable migration considerations:
* [PRIOR_VERSION_HERE migration considerations](https://github.com/LinuxForHealth/FHIR/releases#PRIOR_VERSION_HERE-migration-considerations)

Note: for schema migrations, only the latest version of the fhir-persistence-schema tool must be run.

## Using the Release
Run or extend the Docker image from https://hub.docker.com/r/ibmcom/ibm-fhir-server or download [fhir-install-YOUR_VERSION_HERE.zip](https://github.com/LinuxForHealth/FHIR/releases/download/YOUR_VERSION_HERE/fhir-install-YOUR_VERSION_HERE.zip) and install as described at https://linuxforhealth.github.io/FHIR/guides/FHIRServerUsersGuide.

Executable jar files for the fhir-persistence-schema, fhir-swagger-generator, fhir-bucket, and fhir-path projects are also available:
* [fhir-persistence-schema-YOUR_VERSION_HERE-cli.jar](https://github.com/LinuxForHealth/FHIR/releases/download/YOUR_VERSION_HERE/fhir-persistence-schema-YOUR_VERSION_HERE-cli.jar)
* [fhir-swagger-generator-YOUR_VERSION_HERE-cli.jar](https://github.com/LinuxForHealth/FHIR/releases/download/YOUR_VERSION_HERE/fhir-swagger-generator-YOUR_VERSION_HERE-cli.jar)
* [fhir-bucket-YOUR_VERSION_HERE-cli.jar](https://github.com/LinuxForHealth/FHIR/releases/download/YOUR_VERSION_HERE/fhir-bucket-YOUR_VERSION_HERE-cli.jar)
* [fhir-path-YOUR_VERSION_HERE-cli.jar](https://github.com/LinuxForHealth/FHIR/releases/download/YOUR_VERSION_HERE/fhir-path-YOUR_VERSION_HERE-cli.jar)

Usage is documented in the corresponding README files:
* https://github.com/LinuxForHealth/FHIR/tree/main/fhir-persistence-schema
* https://github.com/LinuxForHealth/FHIR/tree/main/fhir-swagger-generator
* https://github.com/LinuxForHealth/FHIR/tree/main/fhir-bucket
* https://github.com/LinuxForHealth/FHIR/tree/main/fhir-path

For Maven users, all project binaries are posted to Maven Central with a groupId of `org.linuxforhealth.fhir` and a version of `YOUR_VERSION_HERE`.
```