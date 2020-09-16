---
layout: post
title: Webhook usage with CloudIQ
desc: ・Utilisation des Webhooks avec CloudIQ ・
category: note
tags: dell
---

- [Webhook ? What webhook ?](#webhook--what-webhook-)
- [developer.servicenow.com<i class="fas fa-ticket-alt"></i>](#developerservicenowcomi-classfas-fa-ticket-alti)
- [From CloudIQ notification to ServiceNow incident](#from-cloudiq-notification-to-servicenow-incident)
  - [When is it triggered?](#when-is-it-triggered)
  - [Webhook event details](#webhook-event-details)
    - [Headers](#headers)
    - [Payload](#payload)
  - [ServiceNow Scripted REST API](#servicenow-scripted-rest-api)
  - [Configure CloudIQ Webhook](#configure-cloudiq-webhook)
- [What's next?](#whats-next)

Webhook ? What webhook ?
========================
To paraphare [wikipedia](https://en.wikipedia.org/wiki/Webhook) which paraphrases [Altassian](https://developer.atlassian.com/server/jira/platform/webhooks/) a webhook is a user-defined callback over HTTP.

In other terms, it allows users to create new behavior or actions from an HTTP call. It is popular way to have real-time updates with third-party applications.

In context of CloudIQ, you can use the webhook feature to notify 3rd party application of health alert on monitored storage arrays.
At the time of this post publication only health event can trigger a webhook, but it will be extended to other type of events in later releases.

[developer.servicenow.com](https://developer.servicenow.com/dev.do)<i class="fas fa-ticket-alt"></i>
==========================
ServiceNow offers tons of resources to learn and try ServiceNow features on : https://developer.servicenow.com/

One of the greatest feature is to spin an on-demand instance with a release of your choice and sample data. The following tutorial has been implemented and tested with on-demand instances.


From CloudIQ notification to ServiceNow incident
================================================
In this chapter we will present how to integrate CloudIQ with ServiceNow. The objective is to create an SNOW incident from CIQ notification. 

Multiple options have been explored for the prototype (API routing with Sinatra, AWS Lambda) and the easiest and most relevant solution for ServiceNow


When is it triggered?
----------------------
At the time of the publication an event is triggered on health score change.

Webhook event details
---------------------
Useful data is transfered in 

### Headers

| Name              | Value | Description |
|-------------------|-------|-------------|
|x-ciq-event        |string |Indicates the type of event this message represents. At the time of this post only `health-score-change` and `ping` are a valid value |
|x-ciq-event-version|x.y    |Indicates the version of payload contents where x represent the MAJOR field and y represents the MINOR field.|
|x-ciq-delivery-id  |xxxx   |Uniquely identifies the delivery|
|x-ciq-previous-delivery-id|yyyy|This header will be present only if this delivery happens to be a redelivery of a previous delivery. The payload of this redelivery will be exactly the same as that of the previous delivery regardless of the current state of the system.  The CloudIQ GUI has the capability to redeliver a previous delivery.|
|x-ciq-signature    |SHA-256=<GENERATED_SIGNATURE>|This is a SHA string that is generated using the shared (at time of webhook configuration) secret and the payload.  The recipient of the message can generate its own signature using the shared secret and the payload.  If both match, then it can be assumed that CloudIQ sent the message.|
|User-Agent         |string| `DellEMC-CloudIQ-Webhooks/1.0.3`


### Payload
You can check the health-score-payload schema here : 
{% gist 84368abe0dfd504d8a018f57cf487898 health-score-schema.json %}

ServiceNow Scripted REST API
----------------------------

The reference documentation for Scripted REST API is available [here](https://docs.servicenow.com/bundle/paris-application-development/page/integrate/custom-web-services/concept/c_CustomWebServices.html).

![Image](assets/img/snow/01_snow.png){: .size-small}

![Image](assets/img/snow/02_snow.png){: .size-small}

![Image](assets/img/snow/03_snow.png){: .size-small}

![Image](assets/img/snow/04_snow.png){: .size-small}

![Image](assets/img/snow/05_snow.png){: .size-small}

Configure CloudIQ Webhook
-------------------------

From the CloudIQ GUI under Admin > Webhooks > Add a webhook :
* URL ; where a **HTTP POST** operation will be perform.
* Secret ; is pass-phrase that can be used to verify the signature of the event and make sure it comes from CloudIQ. 
* List of systems ; The systems for which the URL should be invoked when an event is triggered.


What's next?
============
In the next article of this serie we will describe how to use CloudIQ webhooks with Serverless provider like AWS Lambda or Azure function.

<!-- TODO
AWS Lambda integration
======================
-->
<!--
Locally with Sinatra
====================
-->

<!-- Sources
=======
https://aws.amazon.com/premiumsupport/knowledge-center/custom-headers-api-gateway-lambda/

https://ngrok.com/

https://requestbin.com/blog/working-with-webhooks/

https://api.slack.com/messaging/webhooks -->