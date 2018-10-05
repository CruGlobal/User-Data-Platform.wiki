## Overview
User Data Platform trackers fire _events_, which are either `GET` or `POST` requests of a [UDP collector](collectors), whenever an event on a website or application takes place. By appending events' parameters and values to the end of those `GET` requests or adding them into the body of `POST` messages, trackers can pass data into the collectors, for processing by the User Data Platform.

The **UDP Tracker Protocol** is the list of all the parameters that UDP trackers use when firing events to push data into the collectors. Each parameter maps onto one or more fields in the **UDP events table** employed in storage. Here we document which field in the UDP events table each parameter added to the query string maps onto.

This documentation should be used by anyone who would like to push data to the User Data Platform using a non-standard tracker or to building their own.  By utilising the parameters documented here, the author of the non-standard tracker can be confident that his / her tracker will work with the rest of the User Data Platform stack, and be confident where the values associated with each parameter on every call will be available to be analyzed by the User Data Platform.

In general, any tracker should follow [Snowplow's Tracker Protocol](https://github.com/snowplow/snowplow/wiki/snowplow-tracker-protocol).  When necessary, the User Data Platform tracker protocol may diverge from this protocol or provide more specificity than offered by the Snowplow Tracker Protocol.

## Website Events
All website tracking should leverage pre-existing trackers provided by Snowplow.

## Mobile App Events


## Server Events
