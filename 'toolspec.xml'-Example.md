## Introduction

This page provides a walkthrough of an example [toolspec.xml](https://github.com/impactcentre/interoperability-framework/blob/master/toolwrapper/default-toolspec.xml), an XML description file for any given command line tool.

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
Additional information on the tool, such as system requirements, download locations, installation procedure and further operating system specific details can be listed here.

Example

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

### services
In this section, a detailed description of the web service(s) and according operations is given. The following elements are available:
* **&lt;service&gt;**<br/>
* **&lt;operation&gt;**<br/>
* **&lt;description&gt;**<br/> 
* **&lt;command&gt;**<br/>
* **&lt;inputs&gt;**<br/> 
* **&lt;Datatype&gt;**<br/>
* **&lt;Required&gt;**<br/> 
* **&lt;CliMapping&gt;**<br/>
* **&lt;Documentation&gt;**<br/>
* **&lt;Default&gt;**<br/>
* **&lt;outputs&gt;**<br/>
* **&lt;Datatype&gt;**<br/>
* **&lt;Required&gt;**<br/>
* **&lt;CliMapping&gt;**<br/>
* **&lt;Documentation&gt;**<br/>
* **&lt;Default&gt;**<br/> 
* **&lt;PrefixFromInput&gt;**<br/>
* **&lt;Extension&gt;**<br/> 
* **&lt;deployTo&gt;**<br/>

Example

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

### deployments
In this section, the local/remote deployments can be configured.<br/>

_This requires that Tomcat is used as the servlet container since the automatic deployment via Maven method requires Tomcat's manager application. If you are not using Tomcat as your servlet container, you need to deploy the WAR manually._<br/>

The following elements are available:

* **&lt;deployment&gt;**<br/>
A single tool can have a multiple deployment descriptors, each of which can in turn be referenced by an attribute 'id'.
* **&lt;identifier&gt;**<br/>
Reference to a human-readable description of the deployment environment (system specs, admin contact).
* **&lt;host&gt;**<br/>
Domain name of the server that the web service shall be deployed to.
* **&lt;ports&gt;**<br/>
Port numbers for HTTP/HTTPS transport to the server.
* **&lt;manager&gt;**<br/>
In this sub-section, the configuration for the Tomcat manager application can be specified.
* **&lt;user&gt;**<br/>
User name of the user with the role 'manager' - can be configured in Tomcat's _tomcat-users.xml_.
* **&lt;password&gt;**<br/>
Password for the user with the role 'manager' - can be configured in Tomcat's _tomcat-users.xml_.
* **&lt;path&gt;**<br/>
URL pattern for the relative path to Tomcat's manager application.<br/>
_Note that on Tomcat version 7.0 or later the default path to the manager application has been altered to 'manager/text'_
* **&lt;toolsbasedir&gt;**<br/>
Here the working directory for the tool can be defined (by default, the CWD is used).
* **&lt;dataexchange&gt;**<br/>
This sub-section holds the mapping of local output files to URLs.
* **&lt;accessdir&gt;**<br/>
Absolute path to the local directory which is used to hold output files from web service operations.<br/>
_Note that the user which is running Tomcat needs to have write permission for this directory_
* **&lt;accessurl&gt;**<br/>
Absolute URL under which the contents of the _accessdir_ are mapped for remote access.<br/>
_Note that this URL should be accessible from the web in order to enable processing with other services_

Example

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
                <port type="http">80</port>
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

Have a look at the [examples](https://github.com/impactcentre/interoperability-framework/tree/master/toolwrapper/examples) for more tools!