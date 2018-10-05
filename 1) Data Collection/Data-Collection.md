# Data Collection

**Table of Contents**
1. [Architecture](#architecture)
2. [What Gets Passed to the UDP](#pass)
3. [Pushing Data to the User Data Platform](#pushing)
4. [How Data is Stored in the User Data Platform](#storing)

<a name="architecture" />

## Architecture
There are two types of data that we generally push to the User Data Platform:  **_User Actions (Events)_** and **_User Profile Information_**.  We describe each action a person takes as an [event](#events).  The primary method we use for collecting, processing, and pushing that data to a data warehouse is using the [Snowplow Pipeline](https://github.com/snowplow/snowplow/wiki/Technical-architecture).  The portion that we use for data collection is shown below.

![](images/2018/09/sp.png)

To breifly explain each sub-system (box):
* **Pushing User Behavioral Data**
  - **Trackers** fire push user events (actions) to the User Data Platform. Currently we have 12 trackers, covering web, mobile, desktop, server and IoT. (For more information see  [Snowplow's trackers documentation](https://github.com/snowplow/snowplow/tree/master/1-trackers)).
  - **Webhooks** allow third-party software to send their own internal event streams to Snowplow Collectors for further processing. [Webhooks](Setting-up-a-webhook) are sometimes referred to as "streaming APIs" or "HTTP response APIs".
* **Collectors** listen for and collect data submitted from trackers and webhooks.
* **Enrichment** cleans up the raw Snowplow events, enriches them and puts them into storage.
* **Storage** is where the events live.  For the User Data Platform, this is in Redshift.

<a name="pass" />

## What Gets Passed to the UDP

The UDP measures _user actions_ and _user profile information_ as events.  An [**event**](https://github.com/snowplow/snowplow/wiki/Events-overview) is something that occurred in a particular point in time. Examples of events include:

- Load a web page
- Add an item to basket
- Enter a destination
- Check a balance
- Search for an item
- Share a video

 Once you have set up one or more [Snowplow trackers](https://github.com/snowplow/snowplow/tree/master/1-trackers), every time an event occurs, the UDP should spot the event, generate a packet of data to describe the event, and send that event into the *User Data Platform data pipeline*.

To get started passing information to the User Data Platform, you need to have a good idea of:

- What events (actions) occur in your website / mobile application / server side systems / factories / call centers / dispatch centers
- What decisions you make based on those events
- What you need to know about those events to make those decisions

### Standard Authored Events
The User Data Platform supports a large number of events "out of the box" (first class citizens), most of which are fairly standard in a web analytics context.  These events were created and are maintained by the Snowplow team. Examples of events that are supported include:

- Page views
- Page pings
- Link clicks
- Form fill-ins (for the web)
- Form submissions
- Transactions

For events that the User Data Platform natively supports, there is generally a specific API for tracking that event type in User Data Platform.

In general, each tracker will have a specific API call for tracking any events that have been defined by the Snowplow team, and you should refer to the [tracker-specific documentation](https://github.com/snowplow/snowplow/wiki/trackers) to make sure that this is set up correctly.

» Read more about [Snowplow authored events](https://github.com/snowplow/snowplow/wiki/Snowplow-authored-events)

### Custom events
If you wish to track an event that Snowplow does not recognise as a first class citizen (i.e. one of the events listed above), then you can track them using either the generic *custom structured event* or *self-describing events* (also called *unstructured events*).

When you track a **structured event**, you get five parameters:

- *Category*: The name for the group of objects you want to track.
- *Action*: A string that is used to define the user in action for the category of object.
- *Label*: An optional string which identifies the specific object being actioned.
- *Property*: An optional string describing the object or the action performed on it.
- *Value*: An optional numeric data to quantify or further describe the user action.

You may wish to track events on your website or application which are not directly supported by Snowplow and which *structured* event tracking does not adequately capture. Your event may have more than the five fields offered by `trackStructEvent`, or its fields may not fit into the category-action-label-property-value model. The solution is Snowplow's [**self-describing events**](https://github.com/snowplow/snowplow/wiki/Custom-events) (also called *unstructured events*). Self-describing events use *self-describing JSON* which can have arbitrarily many fields.

» Read more about [custom events](Custom-events)

### Further Reading

To find out more about the concepts mentioned above and ultimately how to set up custom events and send them to Snowplow pipeline, follow the links below.

- [Events Overall](https://github.com/snowplow/snowplow/wiki/Events-overview)
- [Snowplow authored events](https://github.com/snowplow/snowplow/wiki/Snowplow-authored-events)
- [Custom events](https://github.com/snowplow/snowplow/wiki/Custom-events)
- [Contexts overview](https://github.com/snowplow/snowplow/wiki/Contexts-overview)
- [Event dictionary](https://github.com/snowplow/snowplow/wiki/Event-dictionary)
- [Schema registry](https://github.com/snowplow/snowplow/wiki/Schema-registry)
- [Iglu schema registry](https://github.com/snowplow/snowplow/wiki/Iglu-registry)

<a name="pushing" />

## Pushing Data to the User Data Platform

### Trackers
**Trackers** are client- or server-side libraries which track customer behaviour by sending Snowplow events to a Collector.  The Snowplow open source actively develops new trackers as new demand arises, so you will always find the most up to date list of libraries in their [tracker code & documentation](https://github.com/snowplow/snowplow/tree/master/1-trackers).

For instructions on setting up any type of Snowplow Tracker, [view these docs](https://github.com/snowplow/snowplow/wiki/Setting-up-a-Tracker).


### Tracker Protocols
When pushing any user data If you wanted to create your own Tracker or custom method to push data to the User Data Platform, please follow follow our [[Tracker Protocol|tracker-protocol]].

### Webhooks
**Webhooks** ([wiki](https://en.wikipedia.org/wiki/Webhook)) are a standard method for sending/receiving information between applications.  the UDP allows you to collect events via the webhooks of supported third-party software.  Webhook allow this third-party software to send their own internal event streams to our Collectors for further processing.  Webhooks are sometimes referred to as "streaming APIs" or "HTTP response APIs".

If you would prefer to send data to the User Data Platform via a Webhook, you can either use one of [Snowplow's pre-existing webhooks](https://github.com/snowplow/snowplow/wiki/Setting-up-a-Webhook), or [build your own](https://github.com/snowplow/snowplow/wiki/How-to-integrate-a-webhook-into-Snowplow).

### UDP Specific Parameters
In order for any data to get pushed to the User Data Platform, you'll need to include the server that will collect and process the information.  If your team is operating in a non-secure context, you'll want to use the URL `s.cru.org`.  If you are operating in a secure context, please [contact us for more information](mailto:udp-support@cru.org).

For specifics about what data should go into which field, see the [UDP tracker protocol](tracker-protocol)

<a name="storing" />

## How Data is Stored in the User Data Platform

The User Data Platform stores data in Redshift using [the standard structure](https://github.com/snowplow/snowplow/wiki/Canonical-Event-Model) as set by Snowplow.  Some custom events are sent to Snowplow as custom unstructured events and as contexts, which are referenced in [Snowplow's Canonical Event Model](https://github.com/snowplow/snowplow/wiki/Canonical-Event-Model#specific-unstruct-events-contexts).
