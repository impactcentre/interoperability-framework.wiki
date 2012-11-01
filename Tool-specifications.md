## Introduction

This page provides a walkthrough of an example [tool specification](https://github.com/impactcentre/interoperability-framework/blob/master/toolwrapper/default-toolspec.xml), an XML description file for any given command line tool used for integrating command line tools with the [tool wrapper](https://github.com/impactcentre/interoperability-framework/blob/master/toolwrapper/readme.md). The schema for the tool specifications can be found [here](https://github.com/impactcentre/interoperability-framework/blob/master/toolwrapper/src/main/resources/toolspec.xsd).

The _toolspec.xml_ contains three main sections:

1. **id/installation**: background information on the command line tool

2. **services**: detailed description of the web service(s) and related operations

3. **deployments**: configuration of local/remote deployment parameters

The use of the _toolspec.xml_ is hereafter demonstrated by example of the [copy](http://en.wikipedia.org/wiki/Copy_%28command%29) command.

### id/installation

In this section, background information on the given command line tool is provided. The following elements are available:
* **&lt;id&gt;**<br/> 
Concise identifier for the command line tool.
* **&lt;name&gt;**<br/>
Name of the command line tool.
* **&lt;homepage&gt;**<br/> 
URL of the tool/project homepage.
* **&lt;version&gt;**<br/> 
Version number of the tool/project<br/>
_Note that '.' dots are not supported and will be converted to '-' dashes instead._ 
* **&lt;installation&gt;**<br/> 
Additional information on the tool such as system requirements, download location and installation procedure.
  * **&lt;os&gt;**<br/>
  Operating system specific details can be listed here specified by an attribute **@type**.

Example
```xml
    <id>cp</id>
    <name>Copy</name>
    <homepage>http://en.wikipedia.org/wiki/Cp_%28Unix%29</homepage>
    <version></version>
    <installation>
        <os type="linux">
            Available by default.
        </os>
        <os type="windows">
            Use "CMD.exe /C COPY" instead of "/bin/cp" in the command defined below.
        </os>
    </installation>
```
### services
In this section, a detailed description of the web service(s) and according operations is given. The following elements are available:
* **&lt;service&gt;**<br/>
A tool can have multiple service descriptions, each of which can in turn have the following attributes:<br/>
**@sid** = service ID<br/>
**@name** = service name<br/>
**@type** = migrate<br/>
**@servicepackage** = web service package<br/>
**@contextpathprefix** = prefix for deployment context<br/>
* **&lt;operation&gt;**<br/>
A service can have multiple operations, identified by their attributes **@oid** and **@name**.
* **&lt;description&gt;**<br/>
Human readable description of the operation
* **&lt;command&gt;**<br/>
Command line skeleton with replacement variables encoded by '${value}'
* **&lt;inputs&gt;**<br/>
An operation can have multiple inputs, identified by the attribute @name. For every input, the following child elements need to be provided:<br/> 
  * **&lt;Datatype&gt;**<br/>
  Input datatype - currently supported are 'xsd:anyURI', 'xsd:int', 'xsd:boolean' and 'xsd:string', 'xsd:string_restricted', 'xsd:string_restricted_list'
  * **&lt;Required&gt;**<br/>
  Indicate whether input is required 'true' or only optional 'false' 
  * **&lt;CliMapping&gt;**<br/>
  Name of corresponding replacement variable from the **&lt;command&gt;** element above
  * **&lt;Documentation&gt;**<br/>
  Documentation of the input (will be exposed as WSDL annotation)
  * **&lt;Default&gt;**<br/>
  A default value for the input
* **&lt;outputs&gt;**<br/>
An operation can have multiple outputs, identified by the attribute **@name**. The following child elements need to be provided:<br/> 
  * **&lt;Datatype&gt;**<br/>
  Output datatype - currently supported are 'xsd:anyURI', 'xsd:int', 'xsd:boolean' and 'xsd:string', 'xsd:string_restricted', 'xsd:string_restricted_list'
  * **&lt;Required&gt;**<br/>
  Indicate whether output is required 'true' or only optional 'false'
  * **&lt;CliMapping&gt;**<br/>
  Name of corresponding replacement variable from the **&lt;command&gt;** element above
  * **&lt;Documentation&gt;**<br/>
  Documentation of the output (will be exposed as WSDL annotation)
  * **&lt;PrefixFromInput&gt;**<br/>
  Indicate whether the input file name should be added as a prefix to the output file name
  * **&lt;Extension&gt;**<br/>
  Indicate a suffix to be added to the output file name
* **&lt;deployTo&gt;**<br/>
Specify which of the available deployments (configured below) shall be used by the service

Example
```xml
    <services>
        <service sid="1" name="Simple Copy" type="migrate" servicepackage="eu.impact_project.iif.services" contextpathprefix="/impactservices">
            <description>Service for copying files</description>
            <operations>
                <operation oid="1" name="simpleCopy">
                    <description>Copies a file</description>
                    <command>/bin/cp ${input} ${output}</command>
                    <inputs>
                        <input name="inputUrl">
                            <Datatype>xsd:anyURI</Datatype>
                            <Required>true</Required>
                            <CliMapping>input</CliMapping>
                            <Documentation>URL reference to input file</Documentation>
                            <Default>http://localhost:8080/test.txt</Default>
                        </input>
                    </inputs>
                    <outputs>
                        <output name="output">
                            <Datatype>xsd:anyURI</Datatype>
                            <Required>false</Required>
                            <CliMapping>output</CliMapping>
                            <Documentation>URL reference to output file</Documentation>
                            <PrefixFromInput>input</PrefixFromInput>
                            <Extension>txt</Extension>
                        </output>
                    </outputs>
                </operation>
            </operations>
            <deployto>
                <deployref default="true" ref="local"/>
            </deployto>
        </service>
    </services> 
```
### deployments
In this section, the local/remote deployments can be configured.<br/>

_This requires that [Tomcat](http://tomcat.apache.org/) is used as the servlet container since the automatic deployment via Maven method requires Tomcat's [manager](http://tomcat.apache.org/tomcat-7.0-doc/manager-howto.html) application. If you are not using Tomcat as your servlet container, you need to deploy the WAR manually._<br/>

The following elements are available:

* **&lt;deployment&gt;**<br/>
A tool can have multiple deployment descriptors, each of which are referenced by an attribute **@id**.
* **&lt;identifier&gt;**<br/>
Reference to a human-readable description of the deployment environment (system specs, admin contact).
* **&lt;host&gt;**<br/>
Domain name of the server that the web service shall be deployed to.
* **&lt;ports&gt;**<br/>
Port numbers for HTTP/HTTPS transport to the server. Protocol is determined by attribute **@type**.
* **&lt;manager&gt;**<br/>
In this section, the configuration for the Tomcat manager application can be specified.<br/>
_Note that in Tomcat version 7.0 or later the role name for the manager application has been [altered](http://tomcat.apache.org/tomcat-7.0-doc/manager-howto.html#Configuring_Manager_Application_Access) to 'manager-script'_
  * **&lt;user&gt;**<br/>
  User name of the user with the role 'manager' - can be configured in Tomcat's _tomcat-users.xml_.
  * **&lt;password&gt;**<br/>
  Password for the user with the role 'manager' - can be configured in Tomcat's _tomcat-users.xml_.
  * **&lt;path&gt;**<br/>
  URL pattern for the relative path to Tomcat's manager application.<br/>
  _Note that in Tomcat version 7.0 or later the default path to the manager application has been [altered](http://tomcat.apache.org/tomcat-7.0-doc/manager-howto.html#Supported_Manager_Commands) to 'manager/text'_
* **&lt;toolsbasedir&gt;**<br/>
Here the working directory for the tool can be defined (by default, the CWD is used).
* **&lt;dataexchange&gt;**<br/>
This section holds the mapping of local output files to URLs.
  * **&lt;accessdir&gt;**<br/>
  Absolute path to the local directory which is used to hold output files from web service operations.<br/>
  _Note that the user which is running Tomcat needs to have write permission for this directory_
  * **&lt;accessurl&gt;**<br/>
  Absolute URL under which the contents of the _accessdir_ are mapped for remote access.<br/>
  _Note that this URL should be accessible from the web in order to enable processing with other services_

Example
```xml
    <deployments>
        <deployment id="local">
            <identifier>http://localhost:8080/impact/instances/tomcat1</identifier>
            <host>localhost</host>
            <ports>
                <port type="http">8080</port>
                <port type="https">8043</port>
            </ports>
            <manager>
                <user>tomcat</user>
                <password>tomcat</password>
                <path>manager</path>
            </manager>
            <toolsbasedir></toolsbasedir>
            <dataexchange>
                <accessdir>src/main/webapp/</accessdir>
                <accessurl>http://localhost:8080/impactservices/impact-simplecopy10-service/</accessurl>
            </dataexchange>
        </deployment>
        <deployment id="public">
            <identifier>http://myhost.com/impact/instances/tomcat2</identifier>
            <host>myhost.com</host>
            <ports>
                <port type="https">443</port>
            </ports>
            <manager>
                <user>tomcat</user>
                <password>tomcat</password>
                <path>manager</path>
            </manager>
            <toolsbasedir>local/impactservices/</toolsbasedir>
            <dataexchange>
                <accessdir>local/impactservices/out/</accessdir>
                <accessurl>http://myhost.com/impactservices/out/</accessurl>
            </dataexchange>
        </deployment>
    </deployments>
```
Have a look at the [examples](https://github.com/impactcentre/interoperability-framework/tree/master/toolwrapper/examples) for more tools!