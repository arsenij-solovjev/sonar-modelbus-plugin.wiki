## ModelBus

Once a ModelBus Server is running, one can access it's Repostiory by talking to the WSDL
found at http://127.0.1.1:8080/modelbusrepository?wsdl (if the server is run locally of course).
The WSDL offers methods with which one can traverse the repository

## Metrino (incomplete, since we dont have Metrino yet)
Metrino also provides a WSDL which should allow to give a model and an SMM (http://www.omg.org/spec/SMM/1.0/PDF/), and returns an SMM which contains the calculated metrics.

## Sonar
Sonar defines a plugin as a set of extensions, it is via these extensions that we provide data to
Sonar