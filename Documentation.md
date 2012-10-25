The technical and research partners in IMPACT have developed more than 20 different [tools](http://www.digitisation.eu/tools/) for various stages in the OCR process. Generally speaking, all of these tools operate on image or text data, either by modifying the data or by extracting information from it. IMPACT has therefore also developed an interoperability framework that allows for a loose coupling of these tools and the exchange of data between them.

The IMPACT Interoperability Framework comprises the following components:  
* The [toolwrapper](https://github.com/impactcentre/interoperability-framework/blob/master/toolwrapper/readme.md), a Java application for creating a web service wrapper project for command line tools
* The [web service client](https://github.com/impactcentre/interoperability-framework/blob/master/interfaces/web/wsdl-client/readme.md), a web application that can be used to test the operations of a SOAP web service
* The [generic soap client](https://github.com/impactcentre/interoperability-framework/blob/master/interfaces/web/generic-soap-client/readme.md), a Java library that can execute operations of an arbitrary SOAP web service
* The [results repository service](https://github.com/impactcentre/interoperability-framework/blob/master/interfaces/taverna/t2-webdav/readme.md), a custom SOAP web service that stores files into a WebDAV repository
* The [taverna 2 client](https://github.com/impactcentre/interoperability-framework/blob/master/interfaces/taverna/T2-Client/readme.md), a web application that can be used to remotely execute workflows on [Taverna 2 Server](http://www.mygrid.org.uk/dev/taverna-server/index.html)

In the first step, command line tools are wrapped as web services with the help of the [toolwrapper](https://github.com/impactcentre/interoperability-framework/tree/master/toolwrapper) and according [tool specifications](https://github.com/impactcentre/interoperability-framework/wiki/toolspec.xml).

<p align="center"><img src="http://kbdemo.dnsalias.org/impact/pics/wrapper.png"></p>

Using the derived workflow modules it is then possible to form a pipeline of the tools where the output of one tool is used as input for the next tool.
 
<p align="center"><img src="http://kbdemo.dnsalias.org/impact/pics/flowA.png"><img src="http://kbdemo.dnsalias.org/impact/pics/flowB.png"></p>

An important incentive for creating such a framework is that the historical material that libraries, archives and other content holders are digitising in large quantities is very different in nature. Because there is no optimal combination of tools (called a workflow) for every purpose, users have to be enabled to try and evaluate certain combinations to find their optimal workflow.

<p align="center"><img src="http://kbdemo.dnsalias.org/impact/pics/evaluation.png"></p>
