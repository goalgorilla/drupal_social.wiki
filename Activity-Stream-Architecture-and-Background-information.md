# Introduction
The architecture for the activity stream is build to be pluggable in many ways. First it is good to understand the main concepts of a Message and Activity Entity and how they are connected to each other.

The Message entity is build from a Message Type that contains tokenized text and is created when an event is triggered (e.g. a content entity that is created). The message does not contain the recipients, a list of users, that need to receive this notification and the final output that is displayed from the tokenized output. To store this information we use the Activity entity.

A plugin system is based on three types:

1. Activity actions: Plugin that handles the creation of a Message.
2. Activity context: Responsible to determine which entities are eligible to be used and to which recipients an Activity should be created.
3. Activity destinations: The output systems that have to be used to display the Activity (currently we have 4 activity stream outputs and one for the on-screen notifications.), the plugin should be used when we extend the outputs for other channels such as e-mail or slack.
4. Activity entity condition: This type of plugins adds ability to give more flexibility for activities of one entity type or bundle. For example we have special condition for comments and check whether comment is reply to other comment or not.

# Overview

![](images/activity_stream_overview.jpg)



# How to create a new activity action.

Let's say you want to create a message for when a specific hook is fired. You have probably want create a new ActivityAction plugin and then call it on this hook like this:

    function custom_module_some_specific_hook($entity) {
      /* @var $activity_logger_factory Drupal\activity_creator\Plugin\ActivityActionManager */
      $activity_logger_factory = \Drupal::service('plugin.manager.activity_action.processor');
      /* @var $create_action Drupal\activity_creator\Plugin\ActivityAction\CustomAction */
      $create_action = $activity_logger_factory->createInstance('custom_action');
      $create_action->create($entity);
    }

Then in a message type you can specify the tokenized text, entity, action, context and destination and it should work.

For examples how to create your custom plugins see the src/Plugin folder in the activity_creator module.

# Queue / Cron
Note that most messages are handled by the queuing system in the cron. This can be overridden per message type by enabling the "Create activity items direct instead of in Queue" settings.

In order to run the queue manually you can use ``drush core-cron``. To see the items in the queue workers use ``drush queue-list`` and ``drush queue-run <worker_name>`` to trigger a worker manually.

# Current implementation of activities
| Activity Name  | Profile | Home | Group | Explore | Notifications | Email |
| ------------- | ------------- |------------- |------------- |------------- |------------- | ------------- |
Create comment on authors node or post   | | | | | | x |
| Create comment on node in the community  | x  | | | | | |
| Create comment on node in the group | x | x | x | | | |
| Create comment on post in the community |  x | | | | | |
| Create comment on post in the group |	x | x | x | | | |
| Create comment on post on my profile | | | | | | x |
| Create event | x | x | x | x | x | |
| Create event in group | x | x | x | | x | |
| Create post in a group |  x | x | x | | | |
| Create post in the community | x | x | | x  | | |
| Create post on profile | x | | | | x | |
| Create reply on my comment | | | | | | x |
| Create topic | x | x | x | x | x | |
| Create topic in group | x | x | x | | x | |
