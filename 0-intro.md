# Introduction
Cru's **User Data Platform (UDP)** is comprised of multiple technologies, including [Snowplow](https://github.com/snowplow/snowplow/) for data collection and pipelining, [Global Registry](http://global-registry.org/) for identity management, [Redshift](https://aws.amazon.com/redshift/) for data storage,  [Redash](https://redash.io/) for data analysis (temporary solution until the tool selection process for Cru's reporting tool is complete), and [AWS Lambda](https://aws.amazon.com/lambda/) for realtime machine learning applications.

The primary purpose of the **UDP** is to aggregate action and user data to gain a wholistic picture of each person's interactions with Cru, which can be used for a variety of advanced analytics applications.  The first and primary application of this data is a prediction of each user's placement on a scale of belief, which we can then use to evaluate whether the user can be considered 'Known' and/or 'Moving'.

The **UDP** is comparable to a newer field of marketing technologies called [Customer Data Platforms](https://www.forbes.com/sites/insights-treasuredata/2018/06/20/the-rise-of-the-customer-data-platform-and-what-it-means-to-businesses/), which [differs from CRMs, DMPs, and Data Warehouses](https://econsultancy.com/what-is-a-customer-data-platform-how-is-it-different-from-a-dmp-or-crm/) by its applications.

Here is the latest diagram of the proposed system architecture (still to be updated):

![UDP](images/2018/09/IMG_7306.JPG)
*Anything with a red box around it are outputs, and the diagram starts with the box labeled 'system'.*

## Up Next:
* [[Data Collection|1-data-collection]]
* [[Data Storage|2-data-storage]]
* [[Data Processing|3-data-processing]]
* [[Data Outputs|4-data-outputs]]
