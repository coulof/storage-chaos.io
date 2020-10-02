---
layout: post
title: CloudIQ Webhook to Slack and Teams
desc: ・ Utilisation des Webhooks avec CloudIQ pour s'intégrer avec Slack et Teams ・
category: note
tags: dell
plugin: lightense
---
TL;DR
=====
In this article you will learn how to use [CloudIQ webhooks](https://cloudiq.emc.com/ui/index.html#/webhooks)<i class="fas fa-laptop-code"></i> to send a [Slack](https://api.slack.com/messaging/managing)<i class="fab fa-slack"></i> or [Teams](https://docs.microsoft.com/en-us/microsoftteams/platform/overview)<i class="fab fa-windows"></i> message using serverless providers like [GCP Cloud Functions](https://cloud.google.com/functions)<i class="fab fa-google"></i> or [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html)<i class="fab fa-aws"></i>.

- [TL;DR](#tldr)
- [Intro](#intro)
- [Slack integration](#slack-integration)
  - [Slack app creation](#slack-app-creation)
  - [Google Cloud Functions](#google-cloud-functions)
- [Teams](#teams)
  - [Teams connector creation](#teams-connector-creation)
  - [AWS Lambda](#aws-lambda)
- [What's next?](#whats-next)

# Intro
This article is the second of series about CloudIQ Webhooks. In the previous article, [CloudIQ Webhook to ServiceNow]({% post_url note/dell/2020-10-01-webhook-cloudiq-snow %})<i class="fas fa-expand-arrows-alt"></i>, we discussed how the CloudIQ Webhook can integrate directly with ServiceNow with Scripted REST API. Not every services offers such plasticity and it is sometimes necessary to have an intermediate service to glue the two pieces together.

The serverless computing, sometimes call Function as a service, is a perfect fit to pre-process the CloudIQ webhook data. It is stateless processing design to pass the result to another endpoint, it requires no infrastructure management, and it is a pay-per-use.

In this article we will talk about integrating with messaging systems. The channels and messaging system are part of any digital life since decades. I hope some readers have fond memories of IRC times like I do! Back in the early 00's the best way to contact me was on [QuakeNet](https://en.wikipedia.org/wiki/QuakeNet)<i class="fab fa-wikipedia-w"></i> #baua channel.
Today, Discord, Slack and Teams took over the world and IRC is mostly used by nerds. Enough of nostalgia, let's dive in the implementation !

This tutorial shows how to send CloudIQ health issue to a Slack or a Team channel. For both destination we will use the same pattern, that will make use of :
* [CloudIQ webhooks to send alert]({% post_url note/dell/2020-10-01-webhook-cloudiq-snow %}#configure-cloudiq-webhook)<i class="fas fa-expand-arrows-alt"></i>
* Serverless to process the data
* Incoming webhooks to notify a channel 

# Slack integration
The first case study uses [GCP Cloud Functions](https://cloud.google.com/functions/docs)<i class="fab fa-google"></i>  to receive the health issue event, process it, then send it to a Slack.

For this integration we choose to use [Incoming Webhooks](https://api.slack.com/messaging/webhooks)<i class="fab fa-slack"></i>. Incoming Webhooks are the easiest way to post JSON payload as a Slack message.
By using that mechanism, it simplifies the authentication and authorization to access the channel. Once enabled and approuved by the admin of your Slack workspace you have one URL to post on ; end of story.

Incoming Webhooks come with a few limitations. Since you can only post messages and not retreive them, you can not reply to your message without using the [full API](https://api.slack.com/apis)<i class="fab fa-slack"></i> or the event subscriptions to loop back replies.

As for the serverless piece we will use [python in Google Cloud Functions](https://cloud.google.com/functions/docs/quickstart-python)<i class="fab fa-google"></i>.

## Slack app creation
The first step is to create a Slack app, to do so connect to [https://api.slack.com/apps](https://api.slack.com/apps)<i class="fab fa-slack"></i> then click on create button.

You can there set your application name and the workspace it will apply to.
![create app](assets/img/slack/1.png)

Next, you will return to the homepage and you can click *Add features and functionality* then *Incoming Webhooks*:
![[enable webhook]](assets/img/slack/2.png){: .no-resize.center}

Then you can click on the button to activate the feature *Request to Add New Webhook*:
![[enable webhook]](assets/img/slack/3.png){: .no-resize.center}

The next step is to request to the owner of the workspace the permission to access a channel:
![[permissions]](assets/img/slack/4.png){: .no-resize.center}

Once approuved you will... receive a Slack message to inform you can move on to the next step:
![[approuved]](assets/img/slack/5.png){: .no-resize.center}

The last step is to copy the URL to be used:
![[approuved]](assets/img/slack/6.png){: .no-resize.center}

## Google Cloud Functions
With Slack App ready we can now start t
Compute > Cloud Functions
> <i class="fas fa-gem" style="color:#CC342D"></i> tip of the day: if you need to relaunch the command everytime you save a file you use [rerun](https://github.com/alexch/rerun )<i class="fab fa-github"></i> with:
> `rerun -p *.py -- functions-framework --target slack_notification`

<video controls preload='metadata' onclick='(function(el){ if(el.paused) el.play(); else el.pause() })(this)'>
  <source src='assets/img/slack/demo.mp4' type='video/mp4; codecs="avc1.42E01E, mp4a.40.2"'>
</video>


# Teams
## Teams connector creation

## AWS Lambda

# What's next?

The last article of this series will describe how to use process CloudIQ webhooks on-prem for any type of use-cases.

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
https://api.slack.com/messaging/webhooks
https://docs.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook
-->