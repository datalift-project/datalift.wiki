# Server Deployment
## Compilation

The source code of DataLift is available in Github.

The layout of the source root directory is the following: 

## Installation

At start-up, the Datalift application looks for its main configuration file `datalift-application.properties` in the following locations:

* the `conf` sub-directory of the directory defined by the Java VM system property `datalift.home`;
* the `conf` sub-directory of the directory defined by the environment variable `DATALIFT_HOME`;
* the Java VM classpath if none of the above property/variable is defined.

Note: System properties can be set when running the Java VM from the command line using the -D option of the java command.

Below is an example of Datalift main configuration file implementing the default runtime environment layout and defining the connection to two OpenRDF Sesame 2.x RDF stores. This configuration file assumes that the Java VM system property `datalift.home` is defined:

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
the `-D` option in the Java VM command line arguments).

**Warning**: Prior the first user access to the Datalift application, please make sure that the RDF repositories declared in the Datalift configuration exist.

_Notes about OpenRDF Sesame:_

* OpenRDF Sesame allows specifying the directory where the data of the RDF repositories are persisted to by pointing the Java VM system property `info.aduna.platform.appdata.basedir` to desired location.
* The OpenRDF Workbench application (e.g. http://localhost:8080/openrdf-workbench/) is the easiest way to manage (create, delete, clear...) OpenRDF Sesame RDF repositories.
* In a production environment, none of the OpenRDF web applications (openrdf-workbench and openrdf-sesame) should be made publicly accessible. These URLs should be blocked by the front web server (Apache HTTP server, Microsoft IIS...).

Once the application deployed and the application server successfully started, the following URL should be available:

* `/datalift/sparql: the SPARQL endpoint HTML front end`
* `/datalift/project: the project manager user interface`

## Security

Both authentication and access control are handled by the Apache Shiro security framework ([http://shiro.apache.org/](http://shiro.apache.org/)). Datalift generates the Shiro configuration at start-up from the module security requirements.

In order to support easily adapting the security configuration to the user's environment, all properties in the Datalift configuration file (`datalift-application.properties`) the names of which begin with `*Realm`, `*Matcher` or `securityManager` (“*” meaning any string) are directly copied into the Shiro configuration. Please refer to Shiro documentation ([http://shiro.apache.org/documentation.html](http://shiro.apache.org/documentation.html)) for how to customize Shiro configuration. The default Shiro configuration properties are:

    # Use simple properties file-based authentication for tests
    propertiesRealm = org.apache.shiro.realm.text.PropertiesRealm
    propertiesRealm.resourcePath = ${datalift.home}/conf/datalift-users.properties

This default configuration is suitable for test purposes as it relies on a list of user names stored in a text file with passwords stored in clear text: `${datalift.home}/conf/datalift-users.properties`. By default, it contains a single user (`datalift`, password: `test`). As this file is monitored by Shiro, it is possible to add and remove users or change user passwords without restarting the application.

# Stand-alone Deployment

In addition to the server deployment using a JEE web application container, Datalift comes with a wrapper application that allows running it as a stand-alone application on any laptop or desktop computer (running Mac OS X, Linux or Windows). It includes the OpenRDF Sesame 2 RDF stores.

## Compilation v0.7.1 or superior

The wrapper application is located in the `wrapper` directory of the Datalift source distribution. Running the ant command (see section 1.1) in this directory generates a native application for all supported platforms. To generate the wrapper application for a single platform, use `ant dist-mac` (Mac OS X) or `ant dist-windows` (Linux and Windows), or `ant diet-gen` (generic binary distribution.

**Hint**: Do the following to have the precise location of the build file in your system.

    $ cd wrapper
    $ ant -projecthelp

Once the wrapper compiled, running it starts a Datalift instance for the current user and displays the welcome page (the SPARQL endpoint) in the user's preferred web browser. The wrapper application defines a list of Datalift modules to include in the distribution. By default, these modules are: the SPARQL endpoint, the project manager and the simple converters. To change this list, create a text file named `build.properties` in the wrapper directory that contains, on a single line, the comma-separated list of modules to include:

    $ datalift.wrapper.modules = sparql-endpoint,projectmanager,simple-convert

## Runtime Environment

Opposite to the server deployment, the standalone deployment dispatches the Datalift runtime environment into several directory to be compliant with the expected application file layout of the hosting operating system. This directory structure is automatically created the first time a user starts the application. It includes directories (such as modules and webapps, see below) that allow the user to deploy additional modules or JEE web applications. As for the server deployment, the user can edit the Datalift configuration files (located in the conf directory, see below) to add RDF stores, change log settings, etc.

## Mac OS X

Here are the locations of the Datalift files and directories on Mac OS X ("~" denotes the user's home directory): 

    Path                                                  Purpose
    ~/Library/Application Support/Datalift/conf           The Datalift configuration files
    ~/Library/Application Support/Datalift/modules        User's specific Datalift modules, in addition to the ones bundled with the stand-alone application
    ~/Library/Application Support/Datalift/repositories   The OpenRDF Sesame 2 RDF store persistent storage
    ~/Library/Application Support/Datalift/storage        The Datalift file storage, both public and private
    ~/Library/Application Support/Datalift/webapps        User's specific web applications the user wishes to run alongside the Datalift application
    ~/Library/Caches/Datalift                             Temporary storage directory
    ~/Library/Logs/Datalift                               Datalift log files 

## Windows

Here are the locations of the Datalift files and directories on Windows:

    Path               Purpose
    %APPDATA%\Roaming\Datalift\conf             The Datalift configuration files
    %APPDATA%\Roaming\Datalift\modules          User's specific Datalift modules, in addition to the ones bundled with the stand-alone application
    %APPDATA%\Roaming\Datalift\repositories     The OpenRDF Sesame 2 RDF store persistent storage
    %APPDATA%\Roaming\Datalift\storage          The Datalift file storage, both public and private
    %APPDATA%\Roaming\Datalift\webapps          User's specific web applications the user wishes to run alongside the Datalift application
    %APPDATA%\Roaming\Datalift\temp             Temporary storage directorie
    %APPDATA%\Roaming\Datalift\work             Work storage directorie
    %APPDATA%\Roaming\Datalift\logs             Datalift log files

The `%APPDATA%` environment variable usually points to the `AppData` directory located in the user's home directory (`C:\Documents and Settings\username`) but is hidden by default.

## Linux

Here are the locations of the Datalift files and directories on Linux ("~" denotes the user's home directory):

    Path                      Purpose
    ~/.datalift/conf          The Datalift configuration files
    ~/.datalift/modules       User's specific Datalift modules, in addition to the ones bundled with the stand-alone application
    ~/.datalift/repositories  The OpenRDF Sesame 2 RDF store persistent storage
    ~/.datalift/storage       The Datalift file storage, both public and private
    ~/.datalift/webapps       User's specific web applications the user wishes to run alongside the Datalift application
    ~/.datalift/temp          Temporary storage directorie
    ~/.datalift/work          Work storage directorie
    ~/.datalift/logs          Datalift log files 
