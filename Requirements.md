On this page, the requirements for the project are hold. For each new upcoming requirement, we create a new table or update the requirement in the corresponding table.

### Brief overview
1. Create a plugin for sonar
2. Comprehend and cooperate with ModelBus repository
3. Transfer as many as possible metrics from Metrino to Sonar
4. Select the model
5. Traverse the directory tree
6. Analyse sourcecodes
7. Plugin must work as efficient as possible

### Requirements in detail
***
* **Requirement Number**: 1
* **Requirement**: Create a plugin for sonar
* **Description**: Each sonar plugin has a specific architecture. The created sonar plugin must hold the specifications for a sonar plugin. Additionally, it must be run on a server and offers a WSDL interface.
* **Type**: functional
* **Dependencies**:	-:- (should be done first)
* **Priority**: high
* **State**: **_closed_**
* **Fit Criterion**:	The plugin can be build and runs on a chosen server. A client connects to the Modelbus server and understands the WSDL interface. The client receives a message from the WSDL interface of the Modelbus server. 

***

* **Requirement Number**: 2
* **Requirement**: Comprehend and cooperate with ModelBus repository
* **Description**: ModelBus has an own repository, where it stores artefacts of the tools, which are connected to the ModelBus via adapters. It must be understood, how ModelBus connects to the repository and how an external tool (like a sonar plugin) can do this. 
* **Type**: functional
* **Dependencies**:	#1
* **Priority**: high
* **State**: **_closed_**
* **Fit Criterion**:	The sonar plugin is able to connect to the ModelBus repository via a command. It can fetch the sourcecode for a random project to test, if the connection is established. The sonar plugin can terminate the connection to the respository for a given command.

***

* **Requirement Number**: 3
* **Requirement**: Transfer as many as possible metrics from Metrino to Sonar
* **Description**: The sonar plugin can already fetch model code from the repository. The models are read by Metrino and analyzed by Metrino with OO metrics. The results of the analysis are fetched from metrino by the sonar plugin and visualized on the web interface. Metrino offers a lot of metrics and it should be possible to offer as many metrics from metrino as possible.
* **Type**: functional, partly non-functional
* **Dependencies**:	#4
* **Priority**: high
* **State**: **_open_**
* **Fit Criterion**:	The sonar plugin sends a model to Metrino with the information which OO metric shall be applied. Metrino returns the results. The results are vizualized. The plugin offers to select at least 10 OO metrics of Metrino to apply to the sent model code.

***

* **Requirement Number**: 4
* **Requirement**: Select the model
* **Description**: The sonar plugin can fetch model code from the repository and transform the model into a format which can be read by model metric analyzing tools, like Metrino. 
* **Type**: functional
* **Dependencies**:	#3
* **Priority**: high
* **State**: **_closed_**
* **Fit Criterion**:	The plugin fetched a model. It transforms the model into the format of Metrino. For a test case, the transformed model shall be saved in a file and read successfully by Metrino. 

***

* **Requirement Number**: 5
* **Requirement**: Traverse the directory tree
* **Description**: In the directory tree of sonar plugin, a lot of sourcecode and model code projects are placed. The plugin should be able to analyze all codes from the repository.
* **Type**: functional
* **Dependencies**:	#5
* **Priority**: high
* **State**: **_closed_**
* **Fit Criterion**:	The plugin fetched the whole project tree of the repository. It loads each project into its own directory tree. It traverses the whole directory tree. For each project in its directory tree, it analyzes the code and visualizes it on the web interface.

***

* **Requirement Number**: 6
* **Requirement**: Analyse sourcecodes
* **Description**: The sonar plugin can apply a set of metrics to the fetched sourcecode. The results are visualized with graphs or statistics and can be get via the web interface.
* **Type**: functional
* **Dependencies**:	#2
* **Priority**: high
* **State**: **_cancelled_**, because requirement is infeasible with current Sonar version (could be with future versions)
* **Fit Criterion**:	The plugin fetches normale program source code from the repository. It applies a couple of metrics, which can be chosen from the application interface.

***

* **Requirement Number**: 7
* **Requirement**: Plugin must work as efficient as possible
* **Description**: Plugin must traverse the directory tree fastly. The connection to the ModelBus must provide security standards, but it should not be slow. The results of the analysis should be offerred via the web interface as fast as possible.
* **Type**: non-functional
* **Dependencies**:	#6
* **Priority**: middle
* **State**: **_closed_**
* **Fit Criterion**:	Because of the difficulty of the decision, if it works properly fast, a usability test with the customer must be done, who can tell in a better way, if the product works fast or not.

***