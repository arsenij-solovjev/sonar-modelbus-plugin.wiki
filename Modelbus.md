### Scenario
Imagine, you are in a software developement process. You and your team partners use different developement tools and a lot of artefacts are produced by different team members. In such a case, the artefacts may be inconsitent and a developer needs to make updates and changes by hand to keep them consistent. A tool which would automate this process and do more, is ModelBus.

### What is ModelBus?
It is a model-driven open source framework for the integration of development tools during a [MDE](http://en.wikipedia.org/wiki/Model-driven_engineering) process. It keeps the artefacts of the development process consistent. It offers a communication between tools with the help of adapters: the tools are connected to the bus via adapters and can offer their services to other tools connected to the bus. 

### Goals
* Data Integration: Tools can share (data) models
* Control Integration: Tools connected to the bus can use the service of other connected tools
* Process Integration: Several tools are used together in the development and are highly supported
* Support: Support of distributed [MDE](http://en.wikipedia.org/wiki/Model-driven_engineering) development
* Architecture: Based on SOA

### Architecture

* based on SOA
* central bus-like communication structure
* number of core services
* a copule of model management tools
* different tools can be added to the bus via adapters
* if a tool is connected, it is handled as a service for other tools
* [orchestration](http://www2.htw-dresden.de/~fegis/DA/DA_JAEGER_WEIDENHAGEN_2008/index.html): a lot of tools (with their service) and automation are connected together to a complex system

![ModelBus orchestration](http://www.modelbus.org/modelbus/images/stories/mbconcept.png)
![ModelBus architecture](http://www.modelbus.org/modelbus/images/stories/mbarchitecture.png)

### Features
**Automation of development tasks**
* define tasks as modeling services
* orchestrate defined tasks with other modelling services
* orchestrations can be run automatically (by user or other orchestrations)

**Inbuilt and transparent model management**
* problem: development produces artefacts and developer don't want to care about where they came from and how they have to be imported
* artefacts are acceessed to the rigth model by each connected tool on the ModelBus bus

**Support of large and complex models**
* models often have complex structure
* model A imports parts if model B and B references package C and ...
* thus, a lof ot developers work on the models concurrently
* solution: versioning of (complex) models and model fragments in the _model repository_
* core service _notification_: notification system, which informs about changes to a model

**Distributed and heterogeneous**
* normally, if a tool is updated, different artefacts may be non-compatible together
* this may happen frequently in larger development teams
* but this would be crucial, espepcially for model operations tools (for example tools, which transform models)
* solution: via the adapters, models from the tools are translated into a ModelBus known format
* distribution of models is therefore realized
* data models stay consistent, even when tools are updated

**Built on industry standards**
* Transportation: HTTP, HTTPS, XMPP, CXF, JMS, SOAP
* Core services: Distributed OSGi, SVN, EMF
* ...

### Adapters for tools

* [Doors](http://www.modelbus.org/modelbus/index.php/tooladaptersmenu/modelling-tools/doors)
* [Eclipse Papyrus](http://www.modelbus.org/modelbus/index.php/tooladaptersmenu/modelling-tools/eclipse-papyrus)
* [Enterprise Architect](http://www.modelbus.org/modelbus/index.php/tooladaptersmenu/modelling-tools/enterprise-architect)
* [Eclipse TeamProvider](http://www.modelbus.org/modelbus/index.php/tooladaptersmenu/modelling-tools/modelbus-teamprovider)
* [Office](http://www.modelbus.org/modelbus/index.php/tooladaptersmenu/modelling-tools/office)
* [Rational Software Architect] (http://www.modelbus.org/modelbus/index.php/tooladaptersmenu/modelling-tools/rational-software-architect)
* [Rhapsody] (http://www.modelbus.org/modelbus/index.php/tooladaptersmenu/modelling-tools/rhapsody)
* [Simulink](http://www.modelbus.org/modelbus/index.php/tooladaptersmenu/modelling-tools/simulink)

### User Guide
The [official user guide for ModelBus](http://www.modelbus.org/modelbus/downloads/current/ModelBus_UserGuide_097_v1.9.7.pdf) contains
* everything about ModelBus (features, architecture, ...)
* installation guide
* set-up of protocols (HTTP, HTTPS)
* set-up of ModelBus client in Eclipse
* access to the ModelBus repository
* team synchronization
* core services
* orchestration
* examples

There is also a [FAQ page](http://www.modelbus.org/modelbus/index.php/documentation/faqmenu) and screencasts can be seen [here](http://www.modelbus.org/modelbus/index.php/documentation/screencastmenu) (see also the [YouTube channel of ModelBus](http://www.youtube.com/user/ModelBusOrg)).

ModelBus can be downloaded [here](http://www.modelbus.org/modelbus/index.php/downloads).