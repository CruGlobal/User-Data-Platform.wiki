# Overview
The User Data Platform's data structure is primarily based on the Snowplow data strucutre.  As Snowplow processes data, it lands in the `atomic.events` table.  The data structure is based on Snowplow's [Canonical Event Model](https://github.com/snowplow/snowplow/wiki/Canonical-Event-Model), and we'll maintain this doc for any customizations we do.

### Table of contents:

1. Overview
2. The Snowplow canonical data structure: understanding the individual fields
3. A note about data storage formats
4. Specific unstructured events and custom contexts
