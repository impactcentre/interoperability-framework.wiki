The technical and research partners in IMPACT have developed more than 20 different [tools](http://www.digitisation.eu/tools-resources/) for various stages in the OCR process. Generally speaking, all of these tools operate on image or text data, either by modifying the data or by extracting information from it. IMPACT has therefore also developed an interoperability framework that allows for a loose coupling of these tools and the exchange of data between them.

The [IMPACT Interoperability Framework](http://www.digitisation.eu/tools-resources/interoperability-framework/) comprises the following components:  
* The [toolwrapper](https://github.com/impactcentre/interoperability-framework/blob/master/toolwrapper/readme.md), a Java application for creating a web service wrapper project for command line tools
* The [web service client](https://github.com/impactcentre/interoperability-framework/blob/master/interfaces/web/wsdl-client/readme.md), a web application that can be used to test the operations of a SOAP web service
* The [generic soap client](https://github.com/impactcentre/interoperability-framework/blob/master/interfaces/web/generic-soap-client/readme.md), a Java library that can execute operations of an arbitrary SOAP web service
* The [results repository service](https://github.com/impactcentre/interoperability-framework/blob/master/interfaces/taverna/t2-webdav/readme.md), a custom SOAP web service that stores files into a WebDAV repository
* The [taverna 2 client](https://github.com/impactcentre/interoperability-framework/blob/master/interfaces/taverna/T2-Client/readme.md), a web application that can be used to remotely execute workflows on [Taverna 2 Server](http://www.mygrid.org.uk/dev/taverna-server/index.html)

In the first step, command line tools are wrapped as web services with the help of the [toolwrapper](https://github.com/impactcentre/interoperability-framework/tree/master/toolwrapper/readme.md) and according [tool specifications](https://github.com/impactcentre/interoperability-framework/wiki/Tool-specifications). The derived web service can in turn be wrapped again in a workfow module for the [Taverna](http://www.taverna.org.uk/) workflow system.

<!--<p align="center"><img src="http://succeed1.kbresearch.nl/impact/pics/wrapper.png"></p>-->

Using the workflow modules it is then possible via drag-and-drop operation in the user interface of the workflow system to form a pipeline of the tools where the output of one tool is used as input for the next tool.
 
<!--<p align="center"><img src="http://succeed1.kbresearch.nl/impact/pics/flowA.png"><img src="http://succeed1.kbresearch.nl/impact/pics/flowB.png"></p>-->

An important incentive for creating such a framework is that the historical material that libraries, archives and other content holders are digitising in large quantities is very diverse in nature. Because there is no optimal combination of tools for every source material and purpose, users have to be enabled to try out and evaluate various combinations to determine their optimal processing chain.

<p align="center"><img src="http://150.254.155.253/impact_coc_wordpress/wp-content/uploads/2014/11/IIF.png"></p>

The [myExperiment](http://www.myexperiment.org/groups/235.html) environment, which is integrated with Taverna, is used as the main platform for connecting the resources, such as tools and workflows, with the users in cultural heritage institutions throughout Europe. By means of this Web 2.0 platform people can not only share their workflows, but  also their experiences with applying the tools in their particular context and with their material.

In order to quickly try out individual web services as well as comprehensive workflows several clients/interfaces are available:
* Local client<br/>
For local development and execution, the [Taverna Workbench](http://www.taverna.org.uk/download/workbench/) can be used. It enables you to graphically create, edit and run workflows on your local computer. Taverna Workbench is open source and available for Windows, Linux and OSX.
* Web service client<br/>
For remote execution of individual web services, the [Web service client](https://github.com/impactcentre/interoperability-framework/blob/master/interfaces/web/wsdl-client/readme.md) is provided. It analyses the WSDL file of the web service and presents the operations and the respective input fields to the user. Depending on the type of an input, the user is presented either a simple text input field, or a file upload field. The inserted values are sent to the web service and the resulting return message is displayed. If there are any attached files (for example a converted image) in the returned message, those files can be downloaded via generated links.
* Taverna 2 client<br/>
For remote execution of workflows, the [T2-client](https://github.com/impactcentre/interoperability-framework/blob/master/interfaces/taverna/T2-Client/readme.md) is provided. The user uploads a workflow description to be executed and the application presents the user with the according input fields for the workflow. In addition to uploading a workflow from a local disk, the user can also login to myExperiment and a workflow belonging to the user or to one of the user's groups can be uploaded.
* Web-WF-client _(alpha!)_<br/>
For web-based workflow development and execution, the [Web-wf-design](https://github.com/cneud/web-wf-design) web application can be used. It provides a JavaScript interface to Taverna which enables users to design and execute workflows directly in their browser. Additional documentation is available [here](http://dev.mygrid.org.uk/wiki/display/tavernalite/Documentation).

The following related articles might also be of interest:
* [Schlarb, S. and C. Neudecker: A Heuristic Measure for Detecting Influence of Lossy JP2 Compression on Optical Character Recognition in the Absence of Ground Truth. Archiving 2012 Conference, 12-15 June 2012, Copenhagen, Denmark.](http://www.imaging.org/IST/store/epub.cfm?abstrid=45302)
* [Neudecker, C., S. Schlarb, M. Dogan, P. Missier, S. Sufi, A. Williams and K. Wolstencroft: An experimental workflow development platform for historical document digitisation and analysis. Workshop on Historical Document Imaging and Processing (HIP '11) at ICDAR2011, 16-17 September 2011, Beijing, China.](http://dl.acm.org/citation.cfm?doid=2037342.2037370)
* [Dogan, Z.M., C. Neudecker, S. Schlarb and G. Zechmeister: Experimental workflow design and development in digitisation. QQML2010 Conference, 25-28 May 2010, Chania, Crete, Greece.](http://www.worldscientific.com/worldscibooks/10.1142/8144)