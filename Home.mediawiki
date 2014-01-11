Context-aware applications are capable of autonomously detecting users’ context and react accordingly. Situation-Awareness is one of the techniques used by context-aware application developers for modeling state-of-affairs of interest, by means of composite context information entities, known as ''situations''. Several researches have been conducted in the Situation-Awareness area, with the purpose of providing techniques for modeling and manipulating situations. However, this area of knowledge still lacks of studies for providing proper situation notification management in a distributed environment.

This work proposes a methodology for supporting the development of distributed situation-aware applications. For achieving this goal, we have developed a service-oriented platform, coined ''SiNoS'' (Situation Notification Service), capable of providing: (i) remote situation notification with high level of abstraction and transparence, (ii) notification management of situation lifecycle, (iii) scalability capabilities and (iv) collaborative work between context-aware applications of different domains.

SiNoS is a the result of a dissertation proposal. The [http://www.lprm.inf.ufes.br/sites/default/files/SiNoS%20-%20A%20Situation%20Notification%20Service%20Platform%20(Dissertation%20-%20Caroline%20Rizzi%20Raymundo).pdf dissertation] presents techniques and technologies behind SiNoS’ development and discusses the design decisions and implementation details involved in SiNoS’ realization. As proof-of-concept, we develop a case study that exemplifies the concepts involved in SiNoS’ development and has been implemented by means of a application prototype called ''Jamco''. Finally, we conduct a performance evaluation considering scalability issues.

== Before Starting ==

SiNoS development is based on two main platforms: Drools and SCENE. Drools is a platform that provides a suitable environment for rule-based programming and, additionally, provides a robust support to Complex Event Processing. SCENE is an API for situation management that has been developed aiming to extend Drools’ functions. SCENE inherits the event temporal operations of Drools and applies them over complex situations. Together, SCENE and Drools offer a robust environment for situation detection and manipulation, providing SiNoS with a suitable basis for tackling situation distribution issues.

In order to use SiNoS for distributing situation notifications, one needs to download and install both [http://www.jboss.org/drools/downloads Drools] and [http://situation-api.juplo.com/maven2/br/ufes/inf/lprm/ SCENE]. Previous knowledge about both platforms is also required in order to fully comprehend the content addressed in this brief tutorial. In the sequel we provide some links to tutorials addressing Drools and SCENE functioning.

* [http://docs.jboss.org/drools/release/5.5.0.Final/drools-expert-docs/html_single/index.html Drools Expert - The Rule Language]
* [http://docs.jboss.org/drools/release/5.5.0.Final/drools-fusion-docs/html_single/index.html Drools Fusion - Complex Event Processing Module]
* [http://git.pop-es.rnp.br/scene/tree/master/README.md SCENE Tutorial]

== Architecture ==

SiNoS is a service-oriented platform, which is implemented by means of the publish/subscribe paradigm. There are three main components in SiNoS' overall architecture, which are:
* '''Publisher''': Produces and publishes situation event notifications.
* '''Subscriber''': Listen to situation notifications.
* '''Situation Service''': Receives notification requests from publishers and notifies situation events to subscribers.

Situation notifications are performed by means of ''situation channels'', which are stored and managed in the situation service. Publishers open situation channels in the situation service and publish situation instances into those channels. Subscribers contact the situation service and request their registration in the channels that provide situations of their interest. A particular channel in the situation service may be fed by none or several publishers and may supplies situation notifications to none or several subscribers at a given time. Publishers and subscribers have a dedicated interface API, which are, respectively:

* '''Publisher Helper''': provides a friendlier interface for publishers to communicate with the situation service in order to publish situation instances.

* '''Subscriber Helper''': provides a friendlier interface for subscribers to communicate with the situation service in order to register subscriptions to specific types of situations.

Both helpers are responsible for preventing developers from performing invalid requests and for hiding implementation details that are not related to the developers’ business logic, such as low-level remote communication issues.

![SiNoS' General Architecture](https://www.dropbox.com/s/cpbaopy01q3eaeu/GeneralArchitecture.png)