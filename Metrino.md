![# Metrino](http://al3x.userpage.fu-berlin.de/fixed/github/swp-modelbus/metrino_logo.jpg)

* Official website: [http://www.modelbus.org/modelbus/index.php/metrino]

## Short facts
* Validating models by information quantity and quality
* Uses OCL (Object Constraint Language) and SMM (Software Metrics Metamodel)
* Can be used as stand-alone tool or as ModelBus add-on with additional service features
* Works as a set of support tools in four conceptual phases
* Check of these selectable guidelines result in validation, warnings and/or errors
* Handles UML models, any Domain Specific Modeling Language (DSL) based on MOF
* Manage and compute generated or user-defined, domain specific measures 
* Already includes a set of metrics in the current version
* Supports customizable report generation to different formats
* Supports visualization of computational results, e.g. graphs
* Installation by Eclipse update-site through ModelBus website: http://www.modelbus.org/metrino/downloads/current/site.xml

## Four phases
![four-phases](http://al3x.userpage.fu-berlin.de/fixed/github/swp-modelbus/four-phases.png)

## More
* Slides of the presentation given at the OCL Workshop in Denver: [Generation of Formal Model Metrics for MOF based Domain Specific Models](http://www.modelbus.org/modelbus/images/stories/docs/metrino_oclworkshop.pdf) (Marcus Engelhardt, Christian Hein, Tom Ritter, Michael Wagner)
* Christian Hein, Marcus Engelhardt, Tom Ritter and Michael Wagner: [Generation of Formal Model Metrics for MOF based Domain Specific Languages](http://www.modelbus.org/modelbus/images/stories/docs/metrino_ocl09.pdf), OCL 2009 Workshop at ACM/IEEE Models 09 Conference, USA, September 5th 2009

## Screencasts
Worth seeing, brief presentations about usability and features of Metrino:
* [Short screencast showing the usage of Metrino for UML Models](http://www.modelbus.org/metrino/metrino_short/Metrino-1024x768.htm) - The screen cast shows the evaluation of "hand coded" measures on a UML Model representing the results as tables and KIVIAT graphs
* [Screencast of a Metrino Validation](http://www.modelbus.org/metrino/metrino_validator/metrinoValidatorDemo_v3.htm) - The screen cast shows the generation and evaluation measures on for a DSL based model and the integration into validation framework.

## Problems
* The installation of the current version of Metrino is not possible due to malformed dependencies. Unfortunately a recursively installing of the required dependencies does not help, since they need other dependencies by themselves, resulting in an infeasible search-and-install marathon. [_Screenshot_](http://al3x.userpage.fu-berlin.de/fixed/github/swp-modelbus/installation-problems.png)

## Screenshots
These are only a subset of interesting screenshots taken from the screencasts above:

***
![generic validation by selected measures](http://al3x.userpage.fu-berlin.de/fixed/github/swp-modelbus/screencast01.png)
(generic validation by selected measures)

***
![graphical representation of a selected measurement](http://al3x.userpage.fu-berlin.de/fixed/github/swp-modelbus/screencast02.png)
(graphical representation of a selected measurement)

***
![rules, measures, problems and validation](http://al3x.userpage.fu-berlin.de/fixed/github/swp-modelbus/screencast03.png)
(rules, measures, problems and validation)

***

## Declaration of OCL rules
With the models, we got from the Modelbus service we can start an analysis. Therefore we want to use Metrino, which expects OCL (Object Constraint Language) as a description of the requests. OCL generally spoken is a declarative language for describing rules which apply on UML-Models.

In OCL there are 7 constraints to distinguish:
1. Invariants have to apply on either an instance or an association.
2. Pre- and postconditions have to apply every time, when the according operation begins or ends.
3. Initial and derived values are the constraints for other derived values.
4. You can define new attributes and operations, that are not defined in the model.
5. If there is a state transition, guards have to apply.

With this set of rules, we can define metrics on the models.

You can find a complete OCL specification [here](http://www.omg.org/spec/OCL/2.2/).