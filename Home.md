![Modelbus Sonar Plugin](http://s14.directupload.net/images/121201/sv9t6txw.png)

## Introduction

###  Motivation

Software development processes are usually divided into different phases. Examples are the requirement analysis, the design phase or the testing phase. Different process models like the waterfall model, or the V-model describe this process. A special form of software developement is model driven software developement. In all phases models are in main focus. It’s an important way to deal with complexity of huge systems. 
In order to achieve a seamless integration between tools and the work of the developement team it’s important to decide, how information can be stored and reused in a transparent way. One possible approach is ModelBus. 
We come together as a team to expand ModelBus.

### Our Team

Our team consists of five computer science MSc students who are motivated to find a stable solution for the given task.

* Alexander Dümont ([a-d](https://github.com/a-d))
* Arsenij Solovjev ([arsenij-solovjev](https://github.com/arsenij-solovjev))
* Damla Durmaz ([dildik](https://github.com/dildik))
* Ferhat Beyaz ([fb13](https://github.com/fb13))
* Markus Rudolph ([Lotes](https://github.com/Lotes))
* Sebastian Barthel ([akrillo89](https://github.com/akrillo89))

### The product customer

[Frauenhofer and the Wikipage of the project](https://extsvnsrv.fokus.fraunhofer.de/cc/motion/fu-mde-ws12-13/wiki/WikiStart)

### The Task

Our goal is to expand SONAR to cooperate with ModelBus. 
Sonar is an open source software quality platform. Sonar uses various static code analysis tools such as Checkstyle, PMD,FindBugs to extract software metrics, which then can be used to improve software quality. 
It should be possible to cooperate with the ModelBus repository. Another goal is to be able to use ModelBus's Metrino to calculate metrics on models, and eventually provide new metrics.

## Requirements

1. Create a plugin for sonar
2. Comprehend and cooperate with ModelBus repository
3. Transfer as many as possible metrics from Metrino to Sonar
4. Select the model
5. Traverse the directory tree
6. Analyse sourcecodes
7. Plugin must work as efficient as possible

See [Requirements](https://github.com/arsenij-solovjev/sonar-modelbus-plugin/wiki/Requirements) for a detailled description of them.

## Project Diary
We took notes for all project meetings to protocol the overall progress. You can find the protocols [here](https://github.com/arsenij-solovjev/sonar-modelbus-plugin/wiki/Project-Diary). 

## Progress

Name	Anfang	Frühestes_Ende	Prozent_Abgeschlossen	Priorität
Explore Modelbus	Mo 05.11.12	Fr 09.11.12	100%	500
Explore Sonar	Mo 05.11.12	Fr 09.11.12	100%	5
Sonar documentation	Mo 05.11.12	Fr 09.11.12	100%	5
Sonar plugin documentation	Mo 05.11.12	Fr 09.11.12	100%	5
Modelbus documentation	Mo 05.11.12	Fr 09.11.12	100%	5
Requirements	Mo 05.11.12	Di 20.11.12	100%	8
Software architecture	Mo 12.11.12	Fr 23.11.12	100%	8
Setup Modelbus Repository Server	Mo 19.11.12	Do 06.12.12	64%	10
Example Sonar plugin	Mo 19.11.12	Fr 23.11.12	100%	10
Activity diagram Modelbus Repository, Sonar Plugin and Metrino Service 	Di 20.11.12	Mo 26.11.12	100%	8
Meeting protocols	Mo 19.11.12	Fr 23.11.12	100%	5
Wiki Logo and header	Mo 19.11.12	Mi 21.11.12	100%	3
Installation manual	Mo 26.11.12	Fr 30.11.12	20%	5
Milestone definitions and description	Mo 26.11.12	Fr 30.11.12	20%	5
Multilanguage(different programming languages) support in sonar plugins	Mo 26.11.12	Fr 30.11.12	20%	10
SOAP Client Metrino	Mo 26.11.12	Fr 30.11.12	50%	10


## Overview

1. [Modelbus](https://github.com/arsenij-solovjev/sonar-modelbus-plugin/wiki/Modelbus)
2. [Sonar](https://github.com/arsenij-solovjev/sonar-modelbus-plugin/wiki/Sonar)
3. [Sonar Plugin Architecture](https://github.com/arsenij-solovjev/sonar-modelbus-plugin/wiki/Sonar-Plugin-Architecture)
4. [Sonar Plugin Development](https://github.com/arsenij-solovjev/sonar-modelbus-plugin/wiki/Sonar-Plugin-Development)
5. [Metrino](https://github.com/arsenij-solovjev/sonar-modelbus-plugin/wiki/Metrino)
6. [Installation Manual for Developement](https://github.com/arsenij-solovjev/sonar-modelbus-plugin/wiki/Installation-manual-development)
7. [Known Interfaces](https://github.com/arsenij-solovjev/sonar-modelbus-plugin/wiki/Interfaces) - a short description of the interfaces we will most probably use. Very coarse-grained at the moment
8. [HowTo: SOAP Client](https://github.com/arsenij-solovjev/sonar-modelbus-plugin/wiki/HowTo:-SOAP-Client) - how to generate a client for a .wsdl using the apache cxf maven plugin
9. [Software-Environment & Architecture](https://github.com/arsenij-solovjev/sonar-modelbus-plugin/wiki/Architecture)