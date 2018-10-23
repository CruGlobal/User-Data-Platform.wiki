## Outline
**Table of Contents**
1. [Snowplow Authored Events](#sp)
2. [Custom Events](#custom)
3. [Further Reading](#reading)

<a name="sp" />

## Snowplow Authored Events

Snowplow supports a large number of events "out of the box" (first class citizens), most of which are fairly standard in a web analytics context. Examples of events that we support include:

- Page views
- Page pings
- Link clicks
- Form fill-ins (for the web)
- Form submissions
- Transactions

For events that Snowplow natively supports, there is generally a specific API for tracking that event type in Snowplow.

In general, each tracker will have a specific API call for tracking any events that have been defined by the Snowplow team, and you should refer to the [tracker-specific documentation](trackers) to make sure that this is set up correctly.

» Read more about [Snowplow authored events](Snowplow-authored-events)

<a name="custom" />

## Custom Events

If you wish to track an event that Snowplow does not recognise as a first class citizen (i.e. one of the events listed above), then you can track them using either the generic *custom structured event* or *self-describing events* (also called *unstructured events*).

When you track a [**structured event**](https://github.com/snowplow/snowplow/wiki/Custom-events#structured-event), you get five parameters:

- *Category*: The name for the group of objects you want to track.
- *Action*: A string that is used to define the user in action for the category of object.
- *Label*: An optional string which identifies the specific object being actioned.
- *Property*: An optional string describing the object or the action performed on it.
- *Value*: An optional numeric data to quantify or further describe the user action.

You may wish to track events on your website or application which are not directly supported by Snowplow and which *structured* event tracking does not adequately capture. Your event may have more than the five fields offered by `trackStructEvent`, or its fields may not fit into the category-action-label-property-value model. The solution is Snowplow's [**self-describing events**](https://github.com/snowplow/snowplow/wiki/Custom-events#unstructured-event) (also called *unstructured events*). Self-describing events use *self-describing JSON* which can have arbitrarily many fields.

» Read more about [custom events](https://github.com/snowplow/snowplow/wiki/Custom-events)

<a name="reading" />

## Further Reading

To find out more about the concepts mentioned above and ultimately how to set up custom events and send them to Snowplow pipeline, follow the links in the sidebar.
