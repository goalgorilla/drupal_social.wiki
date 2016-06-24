# Introduction
The architecture for the activity stream is build to be pluggable in many ways. First it is good to understand the main concepts of a Message and Activity Entity and how they are connected to each other.

The Message entity is build from a Message Type that contains tokenized text and is created when an event is triggered (e.g. a content entity that is created). The message does not contain the recipients, a list of users, that need to receive this notification and the final output that is displayed from the tokenized output. To store this information we use the Activity entity.

A plugin system is based on three types:

1. Activity actions: Plugin that handles the creation of a Message.
2. Activity context: Responsible to determine which entities are eligible to be used and to which recipients an Activity should be created.
3. Activity destinations: The output systems that have to be used to display the Activity (currently we have 4 activity stream outputs and one for the on-screen notifications.), the plugin should be used when we extend the outputs for other channels such as e-mail or slack.

# Overview

![](images/activity_stream_overview.jpg)

