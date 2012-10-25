The technical and research partners in IMPACT have developed more than 20 different [tools](http://www.digitisation.eu/tools/) for various stages in the OCR process. Generally speaking, all of these tools operate on image or text data, either by modifying the data or by extracting information from it. IMPACT has therefore also developed an interoperability framework that allows for a loose coupling of these tools and the exchange of data between them.

The IMPACT Interoperability Framework comprises the following components:  
* The [toolwrapper](https://github.com/impactcentre/interoperability-framework/blob/master/toolwrapper/readme.md), a Java application for creating a web service wrapper project for command line tools
* The [web service client](https://github.com/impactcentre/interoperability-framework/blob/master/interfaces/web/wsdl-client/readme.md), a web application that can be used to test the operations of a SOAP web service
* The [generic soap client](https://github.com/impactcentre/interoperability-framework/blob/master/interfaces/web/generic-soap-client/readme.md), a Java library that can execute operations of an arbitrary SOAP web service
* The [results repository service](https://github.com/impactcentre/interoperability-framework/blob/master/interfaces/taverna/t2-webdav/readme.md), a custom SOAP web service that stores files into a WebDAV repository
* The [taverna 2 client](https://github.com/impactcentre/interoperability-framework/blob/master/interfaces/taverna/T2-Client/readme.md), a web application that can be used to remotely execute workflows on [Taverna 2 Server](http://www.mygrid.org.uk/dev/taverna-server/index.html)

In the first step, command line tools are wrapped as web services with the help of the [toolwrapper](https://github.com/impactcentre/interoperability-framework/tree/master/toolwrapper/readme.md) and according [tool specifications](https://github.com/impactcentre/interoperability-framework/wiki/Tool-specifications). The derived web service can in turn be wrapped again in a workfow module for the [Taverna](http://www.taverna.org.uk/) workflow system, a so called composite workflow.

<p align="center"><img src="http://kbdemo.dnsalias.org/impact/pics/wrapper.png"></p>

Using the workflow modules it is then possible via drag-and-drop operation in the user interface of the workflow system to form a pipeline of the tools where the output of one tool is used as input for the next tool.
 
<p align="center"><img src="http://kbdemo.dnsalias.org/impact/pics/flowA.png"><img src="http://kbdemo.dnsalias.org/impact/pics/flowB.png"></p>

An important incentive for creating such a framework is that the historical material that libraries, archives and other content holders are digitising in large quantities is very diverse in nature. Because there is no optimal combination of tools for every source material and purpose, users have to be enabled to try out and evaluate various combinations to determine their optimal processing chain.

<p align="center"><img src="http://kbdemo.dnsalias.org/impact/pics/evaluation.png"></p>

The [myExperiment](http://www.myexperiment.org/groups/235) environment, which is integrated with Taverna, is used as the main platform for connecting the resources, such as tools and workflows, with the users in cultural heritage institutions throughout Europe. By means of this Web 2.0 platform people can not only share their workflows, but  also their experiences with applying the tools in their particular context and with their material.

The following related articles might also be of interest:
* [Schlarb, S. and C. Neudecker: A Heuristic Measure for Detecting Influence of Lossy JP2 Compression on Optical Character Recognition in the Absence of Ground Truth. Archiving 2012 Conference, 12-15 June 2012, Copenhagen, Denmark.](http://www.imaging.org/IST/store/epub.cfm?abstrid=45302)
* [Neudecker, C., S. Schlarb, M. Dogan, P. Missier, S. Sufi, A. Williams and K. Wolstencroft: An experimental workflow development platform for historical document digitisation and analysis. Workshop on Historical Document Imaging and Processing (HIP '11) at ICDAR2011, 16-17 September 2011, Beijing, China.](http://dl.acm.org/citation.cfm?doid=2037342.2037370)
* [Dogan, Z.M., C. Neudecker, S. Schlarb and G. Zechmeister: Experimental workflow design and development in digitisation. QQML2010 Conference, 25-28 May 2010, Chania, Crete, Greece.](http://www.worldscientific.com/worldscibooks/10.1142/8144)