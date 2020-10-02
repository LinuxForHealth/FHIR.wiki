# Overview
The IBM FHIR Server implements version 4.0.1 (R4) of the [HL7 FHIR HTTP API](https://www.hl7.org/fhir/R4/http.html) and supports the full set of FHIR-defined resource types.

For more information on the server and its capabilities, check the [project website](https://ibm.github.io/FHIR).

# Run
1. Run the server
    ```
    docker run -p9443:9443 ibmcom/ibm-fhir-server
    ```
2. Test the server
    ```
    curl -k -i -u 'fhiruser:change-password' 'https://localhost:9443/fhir-server/api/v4/$healthcheck'
    ```

This healthcheck tests the application server's connection to the database and, if successful, should return an "OperationOutcome" with no errors:
```json
{
    "resourceType": "OperationOutcome",
    "issue": [
        {
            "severity": "information",
            "code": "informational",
            "details": {
                "text": "All OK"
            }
        }
    ]
}
 ```

To learn more about what you can do with this server, please see https://www.hl7.org/fhir/R4/http.html.
The default `[base]` URL for the IBM FHIR Server is `https://[host]:9443/fhir-server/api/v4`.

# Configure
The server has two main configuration files:
* /opt/ol/wlp/usr/servers/fhir-server/server.xml
* /opt/ol/wlp/usr/servers/fhir-server/config/default/fhir-server-config.json

## server.xml
The server.xml format is defined by the [OpenLiberty project](https://openliberty.io/docs/ref/config/serverConfiguration.html).
Its possible to override specific portions of the default configuration by dropping your extension into `/opt/ol/wlp/usr/servers/fhir-server/configDropins/overrides`.


### Configure ports
The server is installed with only port 9443 (HTTPS) enabled by default. To change the port numbers, modify the values in the `httpEndpoint` element.

### Configure the keystore/truststore
The server is installed with a default keystore file that contains a single self-signed certificate for localhost.

For production use, you must create and configure your own keystore and truststore files for the FHIR server deployment (that is, generate your own server certificate or obtain a trusted certificate, and then share the public key certificate with API consumers so that they can insert it into their client-side truststore).

### Configure authentication/authorization
The server is installed with a basic user registry that contains a single user named `fhiruser` with a default password of `change-password`.

For production use, you must configure the authentication/authorization for your own use case.
For information about configuring a user registry in Liberty, see https://openliberty.io/guides/security-intro.html#configuring-the-user-registry.

### Configure dataSources
The server includes two dataSource definitions:
* fhirProxyDataSource: a proxy datasource which defers to the fhir-server-config.json for database information
* fhirbatchDS: an optional datasource used for supporting the [FHIR bulk data specification](https://hl7.org/fhir/uv/bulkdata)

## fhir-server-config.json
While the server.xml file is for generic Liberty configuration, the fhir-server-config.json file is for configuration specific to the IBM FHIR Server.

For a full list of supported properties, see [Section 5.1 Configuration properties reference of the User's Guide](https://ibm.github.io/FHIR/guides/FHIRServerUsersGuide#51-configuration-properties-reference).

### Configure persistence
By default, the FHIR server is installed with the JDBC persistence layer configured to use a single-tenant Embedded Derby database.

For production use, we recommend the use of IBM Db2. To modify fhir-server-config.json to use Db2, follow the corresponding steps in the [User's Guide](https://ibm.github.io/FHIR/guides/FHIRServerUsersGuide#341-configuring-the-jdbc-persistence-layer).

To add support for an alternative relational database or "bring your own persistence", see https://ibm.github.io/FHIR/guides/BringYourOwnPersistence.

## Configure your IBM FHIR Server with Docker

There are multiple patterns for configuring your IBM FHIR Server in a repeatable pattern. 

### Copy the configuration as a Layer

Create your own Dockerfile and add a layer to copy your configuration to the image

```
FROM ibmcom/ibm-fhir-server:your-version
COPY --chown=1001:0 fhir-server-config.json /opt/ol/wlp/usr/servers/fhir-server/config/default
COPY --chown=1001:0 overrides/ /opt/ol/wlp/usr/servers/fhir-server/configDropins/
```

### Put the Configuration into a Volume
Copy the existing [configurations](https://github.com/IBM/FHIR/tree/master/fhir-server/liberty-config/config/default) files to a local folder `<local_fhir_config_dir>`

Create a folder for server.xml overrides on your local system `<local_liberty_overrides_dir>`

Run your Docker with the local folders mounted as volumes

```
 docker run -p9443:9443 ibmcom/ibm-fhir-server -v <local_fhir_config_dir>:/opt/ol/wlp/usr/servers/fhir-server/config/
    -v <local_liberty_overrides_dir>:/opt/ol/wlp/usr/servers/fhir-server/configDropins/overrides
```

Note: other combinations and volume mounts are possible. The power with this technique is your configuration is not on ephemeral storage. 

# License

The IBM FHIR Server is licensed under the Apache 2.0 license. Full license text is available at https://github.com/IBM/FHIR/blob/master/LICENSE.

----
FHIR® is the registered trademark of HL7 and is used with the permission of HL7. Use of the FHIR trademark does not constitute endorsement of this product by HL7.

IBM and the IBM logo are trademarks of International Business Machines Corporation, registered in many jurisdictions worldwide. Other product and service names might be trademarks of IBM or other companies. A current list of IBM trademarks is available on ibm.com/trademark.