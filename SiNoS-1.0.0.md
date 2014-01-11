

== SiNoS Service ==

SiNoS Service is an [http://git.pop-es.rnp.br/sinos/blob/master/SiNoS/pkg/sinos.service.0.4.4.jar executable jar], whose service is configured by means of the [http://git.pop-es.rnp.br/sinos/tree/master/SiNoS/sinos.properties sinos.properties] configuration file. This configuration file should be stored in the directory of the jar, otherwise SiNoS uses the default values of the configuration properties.

SiNoS Service's configurable properties are:

{| class="wikitable"
|-
! Property !! Description !! Default Value
|-
| port || Port in which the SiNoS Service should run || 1099
|-
| attempts || Number of attempts to contact a publisher or subscriber || 10
|-
| timeout || Timeout (seconds) for attempting to contact a publisher or subscriber || 60
|-
| channel-inactivity-timeout || Inactivity timeout of a channel (seconds). || 60
|-
| java.util.logging.ConsoleHandler.level || Log levels: SEVERE (errors and exceptions), WARNING (warnings and exceptions) or INFO (debug-level output) || INFO
|}

== Publisher Helper ==

In order to publish situation notification by means of SiNoS, developers should download and import [http://git.pop-es.rnp.br/sinos/blob/master/SiNoS/pkg/sinos.publisher.0.4.4.jar SiNoS' API for publishers]. Javadoc is available [http://git.pop-es.rnp.br/sinos/blob/master/SiNoS/pkg/sinos-javadoc.zip here].

SCENE automatically publishes situation when they are declared as ''public''. A Situation Class is declared as public by adding a ''@Publish'' Java annotation. The ''@Publish'' annotation requires two mandatory parameters, which are the host and port of the SiNoS Service through which instances of this class will be published. The code below shows an example of a public situation class implementation.

 package hospital.symptoms.situation;
 
 import hospital.symptoms.model.Patient;
 import br.ufes.inf.lprm.scene.publishing.Publish;
 import br.ufes.inf.lprm.situation.Role;
 import br.ufes.inf.lprm.situation.SituationType;
 
 @Publish(host="http://symptomsservice.com", port=8080)
 public class Fever extends SituationType {
 
     private static final long serialVersionUID = 1L;
 
     @Role(label = "$patient")
     private Patient patient;
 
     public Patient getPatient() {
         return patient;
     }
 
     public void setPatient(Patient patient) {
         this.patient = patient;
     }
 }

SCENE also allows subscribers to readjust some optional configurations of the communication with the situation service, which are listed in the table below. The values of these configurations are also defined by means of the @Publish annotation properties.

{| class="wikitable"
|-
! Property !! Description !! Default Value
|-
| attempts || Number of attempts for reconnecting to the service after it is disconnected || 20
|-
| delay || Time between each attempt of reconnecting to the service after it is disconnected || 5 seconds
|-
| timeout || Timeout for trying to reconnect to the service after it is disconnected || 5 minutes
|}

SiNoS has been developed in order to allow distinct publishers to submit situations to the same channel, so publishers can control their scalability by dividing the publication task between several computers. SCENE does not require from publishers any additional implementation to manifest their intention on using this scalability feature. To publish situations of the same type, publishers are only required to have access to the implemented classes of the considered public situation and of its participants (e.g., by means of a JAR package).

== Subscriber Helper ==

In order to perform subscriptions for receiving situation notifications, developers should download and import [http://git.pop-es.rnp.br/sinos/blob/master/SiNoS/pkg/sinos.subscriber.0.4.4.jar SiNoS' API for subscribers]. Javadoc is available [http://git.pop-es.rnp.br/sinos/blob/master/SiNoS/pkg/sinos-javadoc.zip here].

SiNoS' API for subscribers provides two classes: Situation Listener and the Service Connection. The Situation Listener is where subscribers define how to process each kind of situation notification. On the other hand, the Service Connection opens communication with an existing SiNoS Service in order to register subscriptions.

=== Situation Listener ===

The Situation Listener is an abstract class that subscribers extend in order to define how to process each kind of notification of a given situation type. The situation type that a given instance of Situation Listener manages is specified by means of Java Generics. For example, the code snippet below exemplifies the instantiation of a new Situation Listener, which has the Fever class as generic type. This way, every
instance of this Situation Listener will handle only situations of type Fever.

 SituationListener<Fever> listener = new SituationListener<Fever>() {
     // Listener’s methods
 }

The Situation Listener contains three implementable methods: ''onDisconnection'', ''onSituationActivation'' and ''onSituationDeactivation''. The ''onDisconnection'' method is mandatory and is invoked by the connected SiNoS Service when the respective subscriber is no longer able to listen to that situation channel, as depicted in the code snippet below.

 @Override
 public void onDisconnection(DisconnectionReason reason) {
 
     if (reason.equals(DisconnectionReason.CHANNEL_OFF)) {
         System.out.println("The channel has been closed.");
 
     } else if (reason.equals(DisconnectionReason.SINOS_OFF)) {
         System.out.println("SiNoS Server has been finished.");
 
     } else if (reason.equals(DisconnectionReason.PUBLISHERS_OFF)){
         System.out.println("There are no publishers connected.");
     }
 
     System.exit(0);
 }

There are three reasons why the service disconnects subscribers:

* '''CHANNEL_OFF''': The channel has been closed by the publisher that has opened it.
* '''SINOS_OFF''': The SiNoS Service has been shut down.
* '''PUBLISHERS_OFF''': The channel has been closed by the service because there are no publishers connected to it.

The other two methods (''onSituationActivation'' and ''onSituationDeactivation'') are optional. The ''onSituationActivation'' is invoked when the service receives a notification about a situation’s activation; the ''onSituationDeactivation'' is invoked on notifications about a situation’s deactivation. Both methods receive as parameter the situation object being notified.

The Situation Listener also provides mirroring functionality. This feature allows subscribers to use published situations in their own Working Memory, as if the situations have been detected locally by the subscriber. Mirroring functionality is enabled by passing a Drools Stateful Knowledge Session to the Situation Listener during its instantiation. By doing so, every notified situation will be automatically inserted in the provided knowledge session. The code snippet below depicts an example in which mirroring functionality is activated. In this example, every
notification about situations of type Fever, either activation or deactivation, will be automatically inserted in the knowledge session provided.

 StatefulKnowledgeSession ksession = initKnowledgeSession();
 
 SituationListener<Fever> listener = new SituationListener<Fever>(ksession) {
     // Listener’s methods
 }

The code snippet below exemplifies a Drools rule that takes advantage of the mirroring functionality. It uses two distributed situations (Headache and Fever) as conditions to generate a third one (Sinusitis). Note that this rule is implemented in the same manner of a rule that handles local situations, which means that the remote issues are completely transparent to developers. Subscribers are only required to have access to the remote situation type classes, as well as the classes of their participants. For example, the subscriber implementing the rule below should have access to the Headache, Fever and Patient classes. For this purpose, the publisher could, for instance, make available a JAR file containing the packages that provide these classes.

 rule "Sinusitis Detection"
     @role(situation)
     @type(Sinusitis)
     when
         $fever : Fever($patient : patient)
         Headache(patient == $patient, this during $fever)
     then
         SituationHelper.situationDetected(drools);
 end

=== Service Connection ===

The Service Connection class registers subscriptions (i.e., instances of Situation Listener) to a specific SiNoS Service. The channel to which the subscription is addressed depends on the situation type handled by the Situation Listener. During the instantiation of a Service Connection, developers must provide the host and port of the SiNoS Service through which situation notifications will be published, as depicted in the code below.

 ServiceConnection service = new ServiceConnection("http://symptomsservice.com", 8080);

A subscription is performed by means of the "subscribe" method, which receives a Situation Listener instance as parameter.

 SituationListener<Fever> listener = new SituationListener<Fever>(ksession) {
     // Listener’s methods
 }
 
 service.subscribe(listener);

A subscribed listener can be unsubscribed by means of the "ubsubscribe" method, which has two variations:
* The first allows to fully unsubscribe a given Situation Listener, i.e., to unsubscribe all the enabled features and implemented methods. By doing so, the unsubscribed handler will no longer be able to listen to any situation notifications, nor use the mirroring functionality, unless it is subscribed again.

 service.unsubscribe(listener);

* The second variation allows unsubscribing a method or feature of a given Situation Listener by its type, which may assume three values: activation, deactivation and mirroring.

 service.unsubscribe(listener, NotificationType.ACTIVATION);