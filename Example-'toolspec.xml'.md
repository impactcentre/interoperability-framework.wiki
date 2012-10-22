## Introduction

This page provides a walkthrough of an example [toolspec.xml](https://github.com/impactcentre/interoperability-framework/blob/master/toolwrapper/default-toolspec.xml), an XML description file for any given command line tool. The use of the _toolspec.xml_ is demonstrated by example of the [copy](http://en.wikipedia.org/wiki/Copy_%28command%29) command.

The _toolspec.xml_ contains three main sections:

1. **id/installation**: background information on the command line tool

2. **services**: detailed description of the web service(s) and related operations

3. **deployments**: configuration of local/remote deployment parameters

### id/installation

In this section, background information on the given command line tool is provided. The following elements are available:
* **&lt;id&gt;**<br/> 
Concise identifier for the command line tool
* **&lt;name&gt;**<br/>
Name of the command line tool in natural language
* **&lt;homepage&gt;**<br/> 
URL of the tool/project homepage
* **&lt;version&gt;**<br/> 
Version number of the tool/project<br/>
_Note that '.' dots are not supported and will be converted to '-' dashes_ 
* **&lt;installation&gt;**<br/> 
Additional information on the tool, such as system requirements, download locations, installation procedure and further operating system specific details can be listed here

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

### deployments
In this section, the local/remote deployments can be configured. The following elements are available:
* **&lt;deployment&gt;**<br/>
A single tool can have a multiple deployment descriptors, which can in turn be referenced by an attribute 'id'.
* **&lt;identifier&gt;**<br/>
Reference to a human-readable description of the deployment environment, i.e. the machine/endpoint.
* **&lt;host&gt;**<br/>
Domain name of the service container that the web service shall be deployed to.
* **&lt;ports&gt;**<br/>
Port numbers for HTTP/HTTPS transport to the service container.
* **&lt;manager&gt;**<br/>
In this sub-section, the configuration for the Tomcat manager application can be specified.
* **&lt;user&gt;**<br/>
User name of the user with the role 'manager' - can be configured in Tomcat's _tomcat-users.xml_.
* **&lt;password&gt;**<br/>
Password for the user with the role 'manager' - can be configured in Tomcat's _tomcat-users.xml_.
* **&lt;path&gt;**<br/>
URL-pattern for the relative path to Tomcat's manager application.<br/>
_Note that on Tomcat version 7.0 or later, the default path to the manager application has been altered to 'manager/text'!_
* **&lt;toolsbasedir&gt;**<br/>
Here the working directory for the tool can be defined (by default, the CWD is used).
* **&lt;dataexchange&gt;**<br/>
This sub-section holds the mapping of local output files to URLs.
* **&lt;accessdir&gt;**<br/>
Absolute path to the local directory which is used to hold output files from web service operations.<br/>
_Note that the user which is running Tomcat needs to have write permission for this directory!_
* **&lt;accessurl&gt;**<br/>
Absolute URL under which the contents of the _accessdir_ are mapped for remote access.<br/>
_Note that this URL should be accessible from the web in order to enable processing with other services._