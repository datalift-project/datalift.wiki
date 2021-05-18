# Server Deployment
## Compilation

The source code of DataLift is available in Github.

The layout of the source root directory is the following: 

## Installation

At start-up, the Datalift application looks for its main configuration file datalift-application.properties in the following locations:

* the conf sub-directory of the directory defined by the Java VM system property datalift.home;
* the conf sub-directory of the directory defined by the environment variable DATALIFT_HOME;
* the Java VM classpath if none of the above property/variable is defined.

Note: System properties can be set when running the Java VM from the command line using the -D option of the java command.

Below is an example of Datalift main configuration file implementing the default runtime environment layout and defining the connection to two OpenRDF Sesame 2.x RDF stores. This configuration file assumes that the Java VM system property datalift.home is defined:

    # The directory where to look for DataLift modules
    datalift.modules.path           = ${datalift.home}/modules
    #
    # The private and public file system storage paths
    datalift.private.storage.path   = ${datalift.home}/storage
    datalift.public.storage.path    = ${datalift.private.storage.path}/public
    #
    # The RDF repositories
    datalift.rdf.repositories       = data, internal
    #
    data.repository.url             = \
           http://localhost:8080/openrdf-sesame/repositories/lifted
    data.repository.default         = true
    #data.repository.username        =
    #data.repository.password        = 
    #
    internal.repository.url         = \
           http://localhost:8080/openrdf-sesame/repositories/internal
    #internal.repository.username    =
    #internal.repository.password    = 

The ${} annotation is a variable reference where is either a Java property defined in the same file or a Java system property (e.g. defined using 
the -D option in the Java VM command line arguments).

**Warning**: Prior the first user access to the Datalift application, please make sure that the RDF repositories declared in the Datalift configuration exist.

_Notes about OpenRDF Sesame:_

* OpenRDF Sesame allows specifying the directory where the data of the RDF repositories are persisted to by pointing the Java VM system property `info.aduna.platform.appdata.basedir` to desired location.
* The OpenRDF Workbench application (e.g. http://localhost:8080/openrdf-workbench/) is the easiest way to manage (create, delete, clear...) OpenRDF Sesame RDF repositories.
* In a production environment, none of the OpenRDF web applications (openrdf-workbench and openrdf-sesame) should be made publicly accessible. These URLs should be blocked by the front web server (Apache HTTP server, Microsoft IIS...).

Once the application deployed and the application server successfully started, the following URL should be available:

* `/datalift/sparql: the SPARQL endpoint HTML front end`
* `/datalift/project: the project manager user interface`

## Security

Both authentication and access control are handled by the Apache Shiro security framework (http://shiro.apache.org/). Datalift generates the Shiro configuration at start-up from the module security requirements.

In order to support easily adapting the security configuration to the user's environment, all properties in the Datalift configuration file (`datalift-application.properties`) the names of which begin with `*Realm`, `*Matcher` or `securityManager` (“*” meaning any string) are directly copied into the Shiro configuration. Please refer to Shiro documentation (http://shiro.apache.org/documentation.html) for how to customize Shiro configuration. The default Shiro configuration properties are:

    # Use simple properties file-based authentication for tests
    propertiesRealm = org.apache.shiro.realm.text.PropertiesRealm
    propertiesRealm.resourcePath = ${datalift.home}/conf/datalift-users.properties

This default configuration is suitable for test purposes as it relies on a list of user names stored in a text file with passwords stored in clear text: `${datalift.home}/conf/datalift-users.properties`. By default, it contains a single user (`datalift`, password: `test`). As this file is monitored by Shiro, it is possible to add and remove users or change user passwords without restarting the application.
Stand-alone Deployment

In addition to the server deployment using a JEE web application container, Datalift comes with a wrapper application that allows running it as a stand-alone application on any laptop or desktop computer (running Mac OS X, Linux or Windows). It includes the OpenRDF Sesame 2 RDF stores 