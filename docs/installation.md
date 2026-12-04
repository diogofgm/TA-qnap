---
layout: default
title: Installation
nav_order: 4
---
# Installation


## Install the QNAP Add-on for Splunk

- Get the QNAP Add-on for Splunk by downloading it from [Splunkbase](https://splunkbase.splunk.com/app/4632/) or browsing to it using the app browser within Splunk Web.
- Determine where and how to install this add-on in your deployment, using the tables on this page.
- Perform any prerequisite steps before installing, if required and specified in the tables below.
- Complete your installation.


## Distributed deployments

Reference the tables below to determine where and how to install this add-on in a distributed deployment of Splunk Enterprise or any deployment for which you are using forwarders to get your data in. Depending on your environment, your preferences, and the requirements of the add-on, you may need to install the add-on in multiple places.

### Where to install this add-on

Unless otherwise noted, all supported add-ons can be safely installed to all tiers of a distributed Splunk platform deployment. See [Where to install Splunk add-ons](https://docs.splunk.com/Documentation/AddOns/released/Overview/Wheretoinstall) in Splunk Add-ons for more information.

This table provides a reference for installing this specific add-on to a distributed deployment of Splunk Enterprise.

| Splunk platform component | Supported | Required | Comments |
| ------------------------- | --------- | -------- | -------- |
| Search Heads              | Yes       | Yes      | Install this add-on to all search heads. |
| Indexers                  | Yes       | Optional | Required for index-time parsing (line breaking and timestamps) if the data is not coming from a heavy forwarder. |
| Heavy Forwarders          | Yes       | Optional | Required for index-time parsing (line breaking and timestamps) when syslog is sent to the heavy forwarder. |
| Universal Forwarders      | No        | No       | This add-on does not run on universal forwarders. |


### Distributed deployment compatibility

This table provides a quick reference for the compatibility of this add-on with Splunk distributed deployment features.

| Distributed deployment feature | Supported | Comments |
| ------------------------------ | --------- | -------- |
| Search Head Clusters           | Yes       | You can install this add-on on a search head cluster for all search-time functionality. |
| Indexer Clusters               | Yes       | |
| Deployment Server              | Yes       | Supported for deploying via Deployment server |


## Installation walkthroughs

The Splunk Add-Ons manual includes an [Installing add-ons](https://docs.splunk.com/Documentation/AddOns/released/Overview/Installingadd-ons) guide that helps you successfully install any add-on to your Splunk platform.
For a walkthrough of the installation procedure, follow the link that matches your deployment scenario:

- [Single-instance Splunk Enterprise](https://docs.splunk.com/Documentation/AddOns/released/Overview/Singleserverinstall)
- [Distributed Splunk Enterprise](https://docs.splunk.com/Documentation/AddOns/released/Overview/Distributedinstall)
- [Splunk Cloud](https://docs.splunk.com/Documentation/AddOns/released/Overview/SplunkCloudinstall)
