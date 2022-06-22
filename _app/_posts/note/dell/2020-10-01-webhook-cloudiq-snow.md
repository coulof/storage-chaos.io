---
layout: post
title: CloudIQ Webhook to ServiceNow 
desc: ・ Utilisation des Webhooks avec CloudIQ pour s'intégrer avec ServiceNow ・
category: note
tags: dell
---
TL;DR
=====
In this article you will learn how to use [CloudIQ webhooks](https://cloudiq.emc.com/ui/index.html#/webhooks)<i class="fas fa-laptop-code"></i> to open a ticket in [ServiceNow](https://www.servicenow.com/)<i class="fas fa-ticket-alt"></i>.

- [TL;DR](#tldr)
- [Webhook ? What webhook ?](#webhook--what-webhook-)
- [ServiceNow Development resources](#servicenow-development-resources)
- [From CloudIQ health issue to ServiceNow incident](#from-cloudiq-health-issue-to-servicenow-incident)
  - [When is a webhook triggered?](#when-is-a-webhook-triggered)
  - [Webhook event details](#webhook-event-details)
    - [Headers](#headers)
    - [Payload](#payload)
  - [ServiceNow Scripted REST API](#servicenow-scripted-rest-api)
    - [What does this code do ?](#what-does-this-code-do-)
  - [Configure CloudIQ Webhook](#configure-cloudiq-webhook)
  - [Full process in video](#full-process-in-video)
  - [Testing](#testing)
- [What's next?](#whats-next)

Webhook ? What webhook ?
========================
To paraphrase [Wikipedia](https://en.wikipedia.org/wiki/Webhook)<i class="fab fa-wikipedia-w"></i> which paraphrases [Atlassian](https://developer.atlassian.com/server/jira/platform/webhooks/)<i class="fas fa-bookmark"></i> a webhook is a user-defined callback over HTTP.

In other terms, it allows users to add a flow of new behavior or actions via an HTTP call. It is a popular way to have real-time updates with third-party applications.

In the context of CloudIQ, you can use the webhook feature to notify 3rd party application of health issue on monitored systems like storage arrays, virtual machines, etc.
At the time of this post publication, only a health issue can trigger a webhook, but it will be extended to other types of events in later releases.

ServiceNow Development resources
================================
ServiceNow offers tons of resources to learn and try ServiceNow features on [developer.servicenow.com](https://developer.servicenow.com/dev.do)<i class="fas fa-ticket-alt"></i>.

One of the most outstanding features is to spin an on-demand instance with a release of your choice and sample data. It is free to create an account, there is no credit card or personal information requested ; just create an account and you can launch an environment.

The following tutorial has been implemented and tested with on-demand instances.

From CloudIQ health issue to ServiceNow incident
================================================
This chapter will present the mechanisms and code to create a ServiceNow incident from CloudIQ health issue notification.

[Incident Management](https://docs.servicenow.com/bundle/paris-it-service-management/page/product/incident-management/concept/c_IncidentManagement.html)<i class="fas fa-ticket-alt"></i> is one of the many ITIL processes that can be orchestrated with ServiceNow. The incident table is the natural destination for CloudIQ health issue.

To keep things simple, we are not creating an asset or CI in the CMDB, but it will be subject to a future publication ;-).  It means that the incident will have the name of the affected system in the description but that asset won’t be used in other processes like SLA management, CI lifecycle, etc.SLA management, CI lifecycle, etc.

Multiple options have been explored for that prototype (API routing with Sinatra, AWS Lambda) ; the easiest and most relevant solution to create the ServiceNow incident is to use the Scripted REST API feature.


When is a webhook triggered?
----------------------------
At the time of the publication, a notification is triggered on health issue change.


Webhook event details
---------------------
Useful data is transferred in [Headers](#headers) and [Payload](#payload).
The [Headers](#headers) have control information; the [Payload](#payload) is a JSON data structure with all the useful details for the notification.


### Headers

| Name              | Value | Description |
|-------------------|-------|-------------|
|x-ciq-event        |string |Indicates the type of event this message represents. At the time of this post only `health-score-change` and `ping` are a valid value |
|x-ciq-event-version|x.y    |Indicates the version of payload contents where x represent the MAJOR field and y represents the MINOR field.|
|x-ciq-delivery-id  |xxxx   |Uniquely identifies the delivery|
|x-ciq-previous-delivery-id|yyyy|This header will be present only if this delivery happens to be a redelivery of a previous delivery. The payload of this redelivery will be exactly the same as that of the previous one; regardless of the current state of the system.  |
|x-ciq-signature    |SHA-256=SIGNATURE|This is a SHA string that is generated using the shared secret and the payload using [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC)<i class="fab fa-wikipedia-w"></i> algorithm.  The recipient of the message can generate the signature using the shared secret and the payload.  If both match, then it can be assumed that CloudIQ sent the message.|
|User-Agent         |string| `DellEMC-CloudIQ-Webhooks/1.0.3`


### Payload
You can check the health-score-payload schema [here](https://gist.github.com/coulof/f5e17057d78ede39a7b66d818996fa53#file-health-score-payload-json)<i class="fab fa-github"></i>.

Below is a sample payload; these fields we will use to create/close the ServiceNow incident with the proposed [Scripted REST API example](#what-does-this-code-do-).
A new notification will be in the attribute `newIssues` ; when a notification is cleared it will be in `resolvedIssues`. `resolvedIssues` contains the same data as when the issue appeared.

```json
{
  "systemDisplayIdentifier": "APM00000000000",
  "systemName": "APM00000000000",
  "systemModel": "Unity 450F",
  "timestamp": 1594138375970,
  "timestampIso8601": "2020-07-07T16:12Z",
  "currentScore": 94,
  "newIssues": [],
  "resolvedIssues": [
    {
      "impact": -6,
      "description": "Host 'lglxxxx.emc.com' is not logged in to both SPs; this host will lose connectivity in the event of failover.",
      "resolution": "This host does not have logged-in paths to both SPA and SPB.  Review your connectivity to ensure that all hosts have a connection to both SPs to ensure High Availability.",
      "ruleId": "HOST_CONNECTIVITY_RULE",
      "category": "CONFIGURATION",
      "impactedObjects": [
        {
          "id": "APM00000000000__HOST__Host_57"
        }
      ]
    }
  ]
}
```

ServiceNow Scripted REST API
----------------------------

The reference documentation for Scripted REST API is available [here](https://docs.servicenow.com/bundle/paris-application-development/page/integrate/custom-web-services/concept/c_CustomWebServices.html)<i class="fas fa-ticket-alt"></i>.

To create the scripted REST and handle the webhook there, are few steps :
1. Create a resource
2. Add a request header to pass the header `x-ciq-event`
3. Add the script to map CloudIQ attributes to ServiceNow ticket fields in the resource.

> ⚠ In the following example, we are not verifying the signature given by `x-ciq-signature` header. Indeed CloudIQ signs the payload with an exact string that is posted. Within the Scripted REST we manipulate a JSON Object, not a string.


{% gist f5e17057d78ede39a7b66d818996fa53 ciq_webhook.js %}

### What does this code do ?
The above example script has the logic to create and close the incident and maps CloudIQ fields to ServiceNow incident parameters.

The `urgency` level is set using the same threshold as CloudIQ green/orange/red.


There is no identifier for matching a CloudIQ health issue with a ServiceNow incident at the moment of the publication.
Therefore to be able to close an incident, we query them on the `description` and `short_description`. If it is an exact match, we assume the two events relate to the same incident.

We are not mapping the `category` to ServiceNow categories as they represent different concepts in each product.

If you want to refine the proposed behavior, you can find more details on CloudIQ Webhook documentation (link to be given) and the [GlideRecord API doc](https://developer.servicenow.com/dev.do#!/reference/api/paris/server/no-namespace/c_GlideRecordScopedAPI)<i class="fas fa-ticket-alt"></i> to manipulate the incident.


Configure CloudIQ Webhook
-------------------------
Once the Scripted REST API is ready, it is time to configure [CloudIQ](https://cloudiq.emc.com/ui/index.html#/webhooks)<i class="fas fa-laptop-code"></i> to trigger the Webhook and call ServiceNow new API.

From the CloudIQ GUI under Admin > Webhooks, you can click on the button *ADD WEBHOOK*.

In the menu you will have to fill the fields:
* *Name* ; to name your webhook
* *Payload URL* ; where an **HTTP POST** operation will be performed.
* *Secret* ; which is the pass-phrase that can be used to verify the event's signature and make sure it comes from CloudIQ.
* *List of systems table* ; where you can select the systems for which the URL should be invoked when an event is triggered.

> At the time of that post, CloudIQ triggers health score changes for storage arrays and Connectrix switches ; not virtual machines.

Full process in video
---------------------

<video controls preload='metadata' onclick='(function(el){ if(el.paused) el.play(); else el.pause() })(this)'>
  <source src='assets/img/snow/ciq_wh_snow.mp4' type='video/mp4; codecs="avc1.42E01E, mp4a.40.2"'>
</video>

Testing
-------
It is possible to test the script works according to your needs by using ServiceNow [REST API explorer](https://developer.servicenow.com/dev.do#!/learn/learning-plans/orlando/technology_partner_program/app_store_learnv2_rest_orlando_introduction_to_the_rest_api_explorer)<i class="fas fa-ticket-alt"></i> to select the namespace for our new script and pass it, at least, the header `x-ciq-event` and the [Payload](#payload).

Another option is to go in CloudIQ and redeliver an existing event like below:

![Image](assets/img/snow/redeliver.gif){: .size-small}

The script below is equivalent to the *REDELIVER* button and allows you to modify the data you want to try-out.
The idea is to copy-paste the *Headers* from CloudIQ UI in a file, the same thing for the *Payload*; you can then tweak them at ease.
{% gist f5e17057d78ede39a7b66d818996fa53 easy_post.sh %}

If you want to trial & error with the webhook feature, another protip is to use [https://webhook.site/](https://webhook.site/)<i class="fas fa-bookmark"></i> as an endpoint. This is a free service, which has straightforward [terms & privacy](https://webhook.site/terms)<i class="fas fa-bookmark"></i>.

Finally, once a Scripted REST API is created, we can call it with [REST API Explorer](https://developer.servicenow.com/dev.do#!/learn/learning-plans/paris/servicenow_application_developer/app_store_learnv2_rest_paris_introduction_to_the_rest_api_explorer)<i class="fas fa-ticket-alt"></i> using the same *Headers* and *Payload* CloudIQ gives. You can have an IDE-like experience in conjunction with the debugger from the resource code editor, which you can launch by clicking on that icon: ![alt text](assets/img/snow/debug_js.gifx){: .no-resize}

What's next?
============
The next article of this series will describe how to use CloudIQ webhooks with Serverless providers like AWS Lambda or Azure function.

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
