SiNoS is a service-oriented platform, which is implemented by means of the publish/subscribe paradigm. There are three main components in SiNoS' overall architecture, which are:
* '''Publisher''': Produces and publishes situation event notifications.
* '''Subscriber''': Listen to situation notifications.
* '''Situation Service''': Receives notification requests from publishers and notifies situation events to subscribers.

Situation notifications are performed by means of ''situation channels'', which are stored and managed in the situation service. Publishers open situation channels in the situation service and publish situation instances into those channels. Subscribers contact the situation service and request their registration in the channels that provide situations of their interest. A particular channel in the situation service may be fed by none or several publishers and may supplies situation notifications to none or several subscribers at a given time. Publishers and subscribers have a dedicated interface API, which are, respectively:

* '''Publisher Helper''': provides a friendlier interface for publishers to communicate with the situation service in order to publish situation instances.

* '''Subscriber Helper''': provides a friendlier interface for subscribers to communicate with the situation service in order to register subscriptions to specific types of situations.

Both helpers are responsible for preventing developers from performing invalid requests and for hiding implementation details that are not related to the developers’ business logic, such as low-level remote communication issues.

[[https://dl.dropboxusercontent.com/u/17170220/GeneralArchitecture.png]]
