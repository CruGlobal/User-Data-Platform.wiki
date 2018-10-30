## Outline
**Table of Contents**
1. [Overview](#overview)
2. [Identity Information](#ids)
2. [Parameters to Adjust](#params)
3. [Guidelines by Data Source](#reading)
  1. [Website Events](#web)
  2. [Mobile App Events](#mob)
  3. [Server Events](#srv)

<a name="overview" />

## Overview
User Data Platform trackers fire _events_, which are either `GET` or `POST` requests of a [UDP collector](collectors), whenever an event on a digital tool (i.e. website, app, server) takes place. By appending events' parameters and values to the end of those `GET` requests or adding them into the body of `POST` messages, trackers can pass data into the collectors, for processing by the User Data Platform.

The **UDP Tracker Protocol** is the list of all the parameters that UDP trackers use when firing events to push data into the collectors. Each parameter maps onto one or more fields in the **UDP events table** employed in storage. Here we document which field in the UDP events table each parameter added to the query string maps onto.

This documentation should be used by anyone who would like to push data to the User Data Platform using a non-standard tracker or by building their own.  By utilising the parameters documented here, the individual setting up their tracker can be confident that their tracker will work with the rest of the User Data Platform, and be confident where the values associated with each parameter on every call will be available to be analyzed in the User Data Platform.

**In general, any tracker should follow [Snowplow's Tracker Protocol](https://github.com/snowplow/snowplow/wiki/snowplow-tracker-protocol). With every event, the `page_url` field is the most important to be populated consistently, as this is a primary field that is used to estimate a person's placement on their scale of belief.**

 This documentation provides greater detail about where certain non-automaticly-collected data should be added to any tracker.

<a name = "ids" />

 ## Identity Information
 With every event, all user identifiers should be submitted via the Org Cru IDS context.  You can find more information on [contexts here](https://github.com/snowplow/snowplow/wiki/Contexts-overview).

 Here's [the structure](https://s3.amazonaws.com/cru-iglu/schemas/org.cru/ids/jsonschema/1-0-3) to follow for the Org Cru ID context.

 <a name="params" />

## Parameters to Adjust
Here is a list of all the parameters that have UDP-specific instructions, depending on the source of the data.

| **Field**       | **Type** | **Description** | **Reqd?** | **Example**    |
|:----------------|:---------|:----------------|:----------|:---------------|
| `app_id`   | text | Application ID. | Yes | 'angry-birds'  |
| `platform`   | text  | Platform  | Yes  | 'web'  |
| `event`         | text     | The type of event recorded | Yes | 'page_view'    |
| `user_id`       | text     | Unique ID set by business | No | '32425' |
| `page_url`      | text     | The page URL    | Yes       | 'http://www.example.com'|
| `page_title`    | text     | Web page title  | No        | 'Using ChartIO to visualize and interrogate Snowplow data - Snowplow Analytics' |
| `se_category`   | text     | Category of event | No     | 'ecomm', 'video' |
| `se_action`     | text     | Action performed / event name | No | 'add-to-basket', 'play-video' |
| `se_label`      | text     | The object of the action e.g. the ID of the video played or SKU of the product added-to-basket | No | 'pbz00123' |
| `se_property`   | text     | A property associated with the object of the action | No | 'HD', 'large' |
| `se_value`      | decimal  | A value associated with the event / action e.g. the value of goods added-to-basket | No | 9.99 |

<a name="guides" />

## Guidelines by Data-Source
Each type of data source has distinct requirements for data as it's being pushed to the User Data Platform.  Here is a breakdown of the User Data Platform-specific isntructions for each field.

<a name="web" />

### Website Events
All website tracking should leverage [pre-existing trackers](https://github.com/snowplow/snowplow/tree/master/1-trackers) provided by Snowplow when possible and follow their standard tracking structure.  The JS tracker is the preferred method for web event tracking because it has many options for collecting a significant amount of data automatically.

Most events tracked by the website tracker are pageview events.  You can also track other types of events, but pageview events are the simplest way to get started tracking user behaviors.  Here's a list of parameters that are important to populate, and the guidelines for how to fill them.

| **Field**       | **Guideline** | **Example**    |
|:----------------|:----------------|:---------------|
| `app_id`   | Use the website URL, and append '-web'. For all development traffic, always append '-dev' to the end of the resultant app_id. | 'www.everystudent.com' OR 'www.everystudent.com-dev'  |
| `platform` | Always use 'web' for website events.  | 'web'  |
| `user_id` | Do not populate this field.  Instead, use the org_cru_id context.  [Contact us](mailto:udp-support@cru.org) if you have questions about how to do this. |  '32425' |

In the event that you want to send more or more detailed data with a pageview or other pre-existing event, there are two options:  **Structured Events and Contexts**.  You'll find more information on these in the [UDP event documentation](events).

Ad URL parameter tracking is also possible.  Either follow [Google's Campaign URL Builder guidelines](https://ga-dev-tools.appspot.com/campaign-url-builder/) or Adobe Analytics Campaign URL guidelines.  You may also use the structured event parameters for additional context with each pageview, or if you need to capture more data with each event, [contact us](mailto:udp-support@cru.org) to discuss building a custom unstruct event or custom context.  We can capture any desired data strcuture using one of these methods.

<a name="mob" />

### Mobile App Events
Unlike websites, mobile app development is less standardized, and so mobile app trackers track less data automatically.
Here's the list of [Snowplow's mobile SDKs](https://github.com/snowplow/snowplow/tree/master/1-trackers) you can use to get started.  Like websites, you'll want to log at least pageview and/or screenview activity for each user.  Here are the specific parameters you'll need to include for each event.

| **Field**       | **Guideline** | **Example**    |
|:----------------|:----------------|:---------------|
| `page_url` | This should be a unique identifier of the location that this interaction occurred. Follows the general structure of 'appname://action/ context_about_where_it_hapened/ and_any_other_hierarchical_information'.  You can use the forward slashes to denote hierarchy of where the event occurred.  | 'missionhub://placement/self-selected/1' OR 'soularium://action/Image_Selection/Deselected'  |
| `app_id`        | For mobile apps, use the all-lowercase name of the app for the product.  For all development traffic, always append '-dev' to the end of the resultant app_id. | 'missionhub', 'missionhub-dev' |
| `platform`      | Always use 'mob' for website events. | 'mob'          |
| `name_tracker`   | all-lowercase app name + tracker software version name  | 'godtools-ios'  |
| `user_id`   | Do not populate this field.  Instead, use the org_cru_id context.  [Contact us](mailto:udp-support@cru.org) if you have questions about how to do this. |  '32425' |
| `page_title`   | Populate this field with any description of the page or screen where the action occurred  | 'Contact Information Screen'  |
| `se_category`   | What category does this action fall in? | 'ecomm', 'video' |
| `se_action`     | The name or description of what action was taken by the user | 'add-to-basket', 'play-video' |
| `se_label`      | The object of the action e.g. an article name, the ID of the video played, or the SKU of a product added-to-basket | 'pbz00123' |
| `se_property`   | A property associated with the object of the action | 'HD', 'large' |
| `se_value`      | A value associated with the event or action e.g. the value of goods added-to-basket | 9.99 |

<a name="srv" />

### Server Events
Some events that are submitted to the User Data Platform are submitted via server-side application tracking.  These may include _code-base level trackers_ or _custom built trackers_.  The general principle for each event is to give the context of where the event occurred in the `page_url` field, and use the `userid` to indicate the user who took the action, not a system identifier.  Again, the

While any Snowplow tracker has the ability to track pageviews or screenviews, server interactions or transactions by users are different from pageviews on content.  If an interaction can't clearly be described as a pageview or screenview, actions taken by users can generally be described using the 'struct' event parameters.  These are the 5 fields that have the prefix `se_`.

If you are unable to fit all the information you would like to track using the 'struct' event parameters, please [contact us](mailto:udp-support@cru.org) about using the _unstructured event_ format to describe the interaction instead.  If the interaction logged by a server-side application is specifically a pageview on content, please follow the general structure outlined in the appropriate tracker documentation to mimic website events or mobile app events.

Here are more specific instructions:

| **Field**       | **Guideline** | **Example**    |
|:----------------|:--------------|:---------------|
| `page_url` | This should be a unique identifier of the location that this interaction occured. Follows the general structure of 'appname://action/ context_about_where_it_hapened/ and_any_other_hierarchical_information'.  You can use the forward slashes to denote hierarchy of where the event occured.  | 'missionhub://placement/self-selected/1' OR 'soularium://action/Image_Selection/Deselected'  |
| `app_id`   | Use the a human-readable all-lowercase name. For all development traffic, always append '-dev' to the end of the resultant app_id. | 'adobecampaign' OR 'adobecampaign-dev' |
| `platform`   | Always use 'srv' for server events.  | 'srv'  |
| `name_tracker`| Human-readable tracker name, including the app name and code-base used for the tracker | 'ert-ruby'  |
| `user_id`     | Do not populate this field.  Instead, use the org_cru_id context.  [Contact us](mailto:udp-support@cru.org) if you have questions about how to do this. | '32425' |
| `page_title`   | Populate this field with any description of the page or screen where the action occured  | 'Contact Information Screen'  |
| `se_category`   | What category does this action fall in? | 'ecomm', 'video' |
| `se_action`     | The name or description of what action was taken by the user | 'add-to-basket', 'play-video' |
| `se_label`      | The object of the action e.g. an article name, the ID of the video played, or the SKU of a product added-to-basket | 'pbz00123' |
| `se_property`   | A property associated with the object of the action | 'HD', 'large' |
| `se_value`      | A value associated with the event or action e.g. the value of goods added-to-basket | 9.99 |
