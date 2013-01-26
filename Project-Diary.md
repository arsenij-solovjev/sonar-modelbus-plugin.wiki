## Meeting 01 - 15.10.2012
The first meeting started with a presentation of the work of the Frauenhofer Institute, which is part of the Frauenhofer Society. The Frauenhofer Society is a german research organization with 60 institutes spread throughout Germany, each focusing on different fields of applied science (as opposed to the Max Planck Society, which works primarily on basic science).

The course is guided by [Prof. Dr. Ina Schieferdecker](http://www.fokus.fraunhofer.de/de/motion/ueber_motion/unser_team/schieferdecker_ina/index.jsp). Our project group works with three computer scientists from the [Frauenhofer Fokus](http://www.fokus.fraunhofer.de) institute in Berlin ([Tom Ritter](http://www.fokus.fraunhofer.de/de/motion/ueber_motion/unser_team/ritter_tom/index.jsp), [Christian Hein](http://www.fokus.fraunhofer.de/de/motion/ueber_motion/unser_team/hein_christian/index.jsp) and Michael Wagner).

At this meeting we first got a general introduction to modelbased engineering. Therefore we reviewed learning methods of abstraction to focus on creating and exploiting domain models (that is, abstract representations of the knowledge and activities that govern a particular application domain), rather than on the computing (or algorithmic) concepts. We also got a small overview over the main software development processes (waterfall model, v-model and so on). Our first task for the following week should be to create an UML diagram with [Papyrus](http://www.eclipse.org/modeling/mdt/papyrus/) for a generic firm.

## Meeting 02 - 22.10.2012
We presented all solutions for the task with the firm. There where surprisingly different solutions for the task. So there were actually no right or wrong solutions. For example: An employee was a full-time, half-time or even extern worker. We modeled that with having an ENUM containing those items. Others used inheritance to model such a system. The next task was to create an UML profile for this firm.

## Meeting 03 - 29.10.2012
The solutions of the UML profile were not as expected. All teams had different profiles and although there is no right and wrong again everybody had problems with Papyrus. In many cases Eclipse just did not react to changes in the diagram or did not do the expected operations. Only one person had no problems with Eclipse, so this person presented its profile. So the difficulty wasnt to create the profile, but to get this plugin working.

## Meeting 04 - 05.11.2012

The first meetings were like an introduction to modelbased engineering. We got a few tasks to do, but nothing fancy. In this meeting the project tasks were presented. There were a bunch of tasks. In most cases a tool for a special case was needed and so we should implement it. We wanted to take the Sonar task and we were lucky, because nobody else wanted to take this task. With the teams we made a small brainstorming to get a feeling for the task. In this brainstorming we collected our knowledge about static code analysis and especially Sonar. Because of the fact some team members already had worked with Sonar, they gave us a short introduction to code analysis with Sonar.

The task for the following week was to install and test Sonar and the Modelbus repository, which is a system containing models and source code, that should be analysed with Sonar (that was our task). Another task was to  work out some first requirements.

## Meeting 05 - 12.11.2012
We presented the requirement list, which of course was not specific enough. We simply did not have much knowledge about the task and about plugin developement for Sonar. Other teams had the same issue, their results were not specific as well.

The task for the following meeting was to specify the requirements more and to provide a first architecture concept. You can find the new requirement list [here](https://github.com/arsenij-solovjev/sonar-modelbus-plugin/wiki/Requirements).

## Meeting 06 (Hackathon) - 23.11.2012
The weekly meeting at university wasnt taking place this week, so we decided to meet and work together in the team. We therefore organized a hackethon, where we installed the software (some had build problems during the installation of the components). We also worked out an architecture concept and created a few diagrams to show our progress.

## Meeting 07 - 26.11.2012
We presented our new requirements and the architecture. Our architecture concept was regarded to be good enough, so we are good to start the developement of the plugin.

![Architecture Concept](https://dl.dropbox.com/s/x1grqpxeh6ovm97/architecture.png?dl=1)

![Architecture Sequence Diagram](https://dl-web.dropbox.com/get/Modellgetriebene%20Softwareentwicklung/presentation_architecture/sonarPlugin.PNG?w=79dbb5af)

From now on, we focus on more technical tasks.

## Meeting 08 - 03.12.2012
At this meeting, we presented the current results. The result is, that our WSDL client can connect to the ModelBus repository. The ModelBus service is now successfully driven on our test system and it is planned to connect successfully to the Metrino service.

In the discussion with the project head members, they suggested to use a customer instead of a WSDL client to connect to the ModelBus repository. The customer is a type of client servive, which do not communicate with the service with WSDL but instead connects directly to the Java interface of ModelBus.

After discussing this point, other questions arised conerning object-oriented metrics for models:

* What kind of properties can be analysed on object-oriented code?
* Into what extend can analyse of object-oriented code applied to object-oriented models?
* Requirement: Sonar shall be capable to analyse object-oriented code, too. These analysis shall be applied to models, too.

## Meeting 09 - 10.12.2012
At the beginning of this meeting, we presented our current results and reported some problems. Our biggest problem was, that during the installation process of Metrino, a lot of Eclipse libraries must be installed by hand. As we reported this problem to the organizer of this course, he answered that in theory, a manually installation of Eclipse libraries is not required but in practice, some Eclipse libraries must be integrated.

Another discussion point was, that we wrote a message to the developers of ModelBus and Metrino and asked them about a consumer, which can connect to the ModelBus repository without an own WSDL client. We tried it with the consumer but unfortunately, it did not work. Therefore, we connected manually to the ModelBus repository. Additionally, we wanted to connect to the Metrino service but we discovered, that Metrino can just be reached locally. Even in the same network, the connection did not work.

We explained our organizer, that we still not know how to send our metrics to Metrino, thus we need an API documentation.

We told our organizer about the complex installation process of ModelBus: To configure ModelBus, the ModelBus-Root for the local service must be pointed to a config file, which points to a remote server. 

An additional discussion point was, that there is no list of dependent libraries for the configuration of ModelBus.

Our organizer told us, that he will send us a front-end for the Metrino service, so that we can understand which metrics Metrino can use.

The last point of discussion was, that one of our team members had the idea, that models can be translated into Java code, which can then be analyzed statically by Sonar. But this would break a requirement, which says that a model must be analysable, too.

### In brief:

* Integration of Metrino in Eclipse needs a lot of libraries
* Communication to ModelBus not possible with consumer (until now)
* Metrino service can not be reached in the same network (just on localhost)
* Metrino API documentation is missing
* inconvenient configuration of ModelBus
* No list of dependent libraries available
* Models may not be transformed to Java code, thus must be analyzed as models

## Meeting 10 - 17.12.2012
- Checkout des Modelbus repositories im PLugin funktioniert nicht, wir erhalten eine ServiceConstructionException. In der Standalone Java-Anwendung funktioniert der Checkout.
- Wir sollen eine Mail an die Modelbus-Leute schicken mit unserem Fehler und auf eine Antwort warten.
- Metrino-Service hat Funktion checkModels, die keinen Rückgabewert hat. Wie soll das funktionieren? In der WSDL ist der Rückgabewert enthalten, in dem generierten Client aber nicht mehr.
- Bei einem Model-check kommt es zu einer SVN Exception. Haben die Vermutung, dass das Model in einem Repository eingecheckt werden muss bevor es analysiert wird.
- Lektion aus dem Meeting: Wenn die Projektleitung zwei Tage nicht auf Emails antwortet, sollen wir "nachtreten"

## Meeting 11 - 07.01.2013
- Alexander Dumont hat vorgestellt
- hatten letzte Woche einen Hackathon
- Metrino läuft auf eigenen Server
- brauchen jedoch Proxy, um es zu erreichen
- im Modelbus Repo liegen Model Dateien
- Wir wollen testweise eine Datei einchecken
- Kriegen allerdings immer eine fehlermeldung
- Hätten gern den Sourcecode von modelbus, um es zu debuggen
- Tom sagte, er kann den Fehler nicht finden, ohne den Code zu kennen
- Schlägt vor, dass Markus am nächsten Tag (Dienstag) am Frauenhofer vorbeikommen kann
- Alex hat auch berichtet, dass Sonar nicht unterschiedliche Sprachen auf einmal analysieren kann
- man müsste dafür ein eigenes Macen Modul pro Sprache erzeugen
- und das sei nicht Sinn der Aufgabe

At this meeting, we presentde our results of the last hackathon on xxxxx
We explained, that the Metrino service is running on our server on openstoryboard.org. 
The problem is, that we want to reach the service from the outside of the network. Therefore 
we need a proxy. 

We explained that we wanted to check in a model as an .smm file. The problem is, 
that there is a warning, which confused the group. It is not clear, if our 
application would run without errors if this warning still remains. To examine the 
reason for this warning, we asked the leader of the course for the source code 
of ModelBus, so that we can debug it. For this purpose, the leader offered one student of 
our group to visit him at Frauenhofer, so that they can examine the code together. 

Additionally, we explained that it is not possible to run sonar in that way, that it can check source 
code of different languages within one instance. For each source language, a new maven module would be 
needed and therefore, running sonar for different source languages within one sonar instance is not possible.

## Meeting 12 - 14.01.2013
- neues Sequenzdiagramm
- Interaktion mit Metrino und Sonar wird beschrieben
- 2 Mails, wie man Metrino mit checkModel anfragt
- da Problem: Werte sind nicht aktuell und Warnung wird ausgegeben, welches aussagt, dass es dort ein Problem gibt
- smm runterladen, parsen und anzeigen - ist bereits vorhanden
- allerdings selbes Problem wie letzte Woche --> Es läuft nicht in Sonar
- Antwort von Sonar Mailingliste, wie man das umgehen könnte (wird ausprobiert)
- Parsen: Muss noch gemacht werden
- Jemand schlazu gemacht, wie man das in GUI anzeigt
- Number of classes und Number of packages sollten erst mal funktionieren
- Problem: Ergebnis Model schien nicht cerändert zu sein
- Lösungsvorschlag: Man könnte Zeitstempel vergleichen
- Metrino macht nämlich Zeitstempel rein
- Wenn Mailingliste Lösung nicht geht, müssen wir es umgehen mit externe ausführbare Lösung

## Meeting 13 - 21.01.2013
Hat nicht stattgefunden. Wir haben uns bei Skype getroffen, da wir zu heute Aufgaben hatten: Zusehen, wie man Ergebnisse an SOnar GUI senden kann. XML Parser schreiben. Wir haben bei Skype darüber geredet, welche Anforderungen in welche Art erfüllt werden müssen (wie viele Metriken müssen wir abdecken?) und wie wir verschiedene Value-Werte in der Beispie-XML-Datei nterscheiden können (Timestamp)

## Meeting 14 - 26.01.2013
Heute haben wir einen Hackathon.
- wir wollen alle einzelteile zusammenfügen
- zuerst haben wir die SMM-Datei (Beispiel-XML) ins ModelBus Repo eingecheckt
- nun versuchen wir, den SMM-Parser ins bestehende Projekt einzubinden
- das Resource-Objekt schreiben wir nun so um, dass es einen InputStream verwendet
- Grund: Aus dem Repo laden wir die Models ja runter und da wollen wir sie als InputStream verwalten
- so können wir das ausgecheckte direkt an den Parser übertragen, statt es in einer Datei abzulegen

- Sebastian und Alexander erarbeiten gerade Metriken
- Sie überlegen sich einige und schreiben dazu OCL auf (Fragen, wie genau sie gearbeitet haben)
- Im gelieferten ModelBus Eclipse Projekt kann man über die GUI Metriken erstellen
- Allerdings geht es nicht, es wird immer eine Exception geliefert: 

java.lang.ClassCastException: org.eclipse.uml2.uml.internal.impl.ModelImpl cannot be cast to SoftwareMetricsMetamodel2.SMMModel
	at SoftwareMetricsMetamodel2.presentation.AbstractSoftwareMetricsMetamodel2Editor$10.execute(AbstractSoftwareMetricsMetamodel2Editor.java:1352)
	at org.eclipse.ui.actions.WorkspaceModifyOperation$1.run(WorkspaceModifyOperation.java:106)
	at org.eclipse.core.internal.resources.Workspace.run(Workspace.java:2344)
	at org.eclipse.ui.actions.WorkspaceModifyOperation.run(WorkspaceModifyOperation.java:118)
	at org.eclipse.jface.operation.ModalContext$ModalContextThread.run(ModalContext.java:121)

Deshalb müssen sie per Hand Metriken anlegen (mit OCL)
