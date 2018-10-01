# Data Collection

**Table of Contents**
- [Architecture](#architecture)
- [What Gets Passed to the UDP](#pass)
- [Pushing Data to the User Data Platform](#pushing)

<a name="architecture" />

## Architecture
There are two types of data that we generally push to the User Data Platform:  **_User Actions (Events)_** and **_User Profile Information_**.  We describe each action a person takes as an [event](#events).  The primary method we use for collecting, processing, and pushing that data to a data warehouse is using the [Snowplow Pipeline](https://github.com/snowplow/snowplow/wiki/Technical-architecture).  The portion that we use for data collection is shown below.

![](images/2018/09/sp.png)

To breifly explain each sub-system (box):
* **Pushing User Behavioral Data**
  - **Trackers** fire push user events (actions) to the User Data Platform. Currently we have 12 trackers, covering web, mobile, desktop, server and IoT. (For more information see Snowplow's [trackers documentation](https://github.com/snowplow/snowplow/tree/master/1-trackers)).
  - **Webhooks** allow third-party software to send their own internal event streams to Snowplow Collectors for further processing. [Webhooks](Setting-up-a-webhook) are sometimes referred to as "streaming APIs" or "HTTP response APIs".
* **Collectors** listen for and collect data submitted from trackers and webhooks.
* **Enrichment** cleans up the raw Snowplow events, enriches them and puts them into storage.
* **Storage** is where the Snowplow events live.  For User Data Platform, this is in Redshift.

<a name="pass" />
## What Gets Passed to the UDP

The UDP measures _user actions_ and _user profile information_ as events.  An **event** is something that occurred in a particular point in time. Examples of events include:

- Load a web page
- Add an item to basket
- Enter a destination
- Check a balance
- Search for an item
- Share a video

 Once you have set up one or more [Snowplow trackers](Setting-up-a-tracker), every time an event occurs, Snowplow should spot the event, generate a packet of data to describe the event, and send that event into the *Snowplow data pipeline*.

To get started passing information to the UDP, you need to have a good idea of:

- What events (actions) occur in your website / mobile application / server side systems / factories / call centers / dispatch centers
- What decisions you make based on those events
- What you need to know about those events to make those decisions

For more information on events, see the [[events doc|events]]

<a name="pushing" />
## Pushing Data to the User Data Platform

### Trackers
**Trackers** are client- or server-side libraries which track customer behaviour by sending Snowplow events to a Collector.  The Snowplow open source actively develops new trackers as new demand arises, so you will always find the most up to date list of libraries in their [tracker code & documentation](https://github.com/snowplow/snowplow/tree/master/1-trackers).

For instructions on setting up any type of Snowplow Tracker, [view these docs](https://github.com/snowplow/snowplow/wiki/Setting-up-a-Tracker).

### Tracker Protocols
When pushing any user data If you wanted to create your own Tracker or custom method to push data to the User Data Platform, please follow follow our [[Tracker Protocol|tracker-protocol]].

### Webhooks
**Webhooks** ([wiki](https://en.wikipedia.org/wiki/Webhook)) are a standard method for sending/receiving information between applications.  Snowplow allows you to collect events via the webhooks of supported third-party software.  Webhook allow this third-party software to send their own internal event streams to our Collectors for further processing.  Webhooks are sometimes referred to as "streaming APIs" or "HTTP response APIs".

If you would prefer to send data to the User Data Platform via a Webhook, you can either use one of [Snowplow's pre-existing webhooks](https://github.com/snowplow/snowplow/wiki/Setting-up-a-Webhook), or [build your own](https://github.com/snowplow/snowplow/wiki/How-to-integrate-a-webhook-into-Snowplow).
