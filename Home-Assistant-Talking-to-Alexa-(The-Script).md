# Goals

* install the script
* configure the script
* check the connection

# Prerequisites

You have [created a Custom Skill](./Alexa-Talking-to-Home-Assistant-(The-Skill)). Have the ID of the skill at hand. You can find this on the [Alexa Developer Console](https://developer.amazon.com/alexa/console/ask) by clicking "Copy Skill ID" on the skill you created.

![Screenshot of the skills overview with the copy skill ID button](https://user-images.githubusercontent.com/1227339/210135148-1481bdd4-3d45-448a-976e-ddd6684cb1df.png)

You have the ID of your media player at hand (i.e. an Echo device) to set into `media_player.<Your Media Player>` for testing. In doubt go to _**Developer Tools > STATES**_ and search for it.

<img width="536" alt="Screenshot of a search for media players" src="https://user-images.githubusercontent.com/1227339/210237728-f59aca47-1ef4-43b4-81b1-05b94984c67b.png">

# Installing the script

The following steps and examples are using this script to connect to Alexa. Make sure to install it i.e. into `/config/scripts.yaml`.

Using Alexa Media Player:

Note: Replace `<Skill ID>` with your skill's ID number.
<details><summary>Click to expand</summary>

```yaml
alias: Alexa Media Player: Actionable Notification"
description: Activates an actionable notification on a specific Echo device
fields:
  text:
    description: The text you would like alexa to speak.
    example: 'What would you like the thermostat set to?'
  event_id:
    description: Correlation ID for event responses
    example: 'ask_for_temperature'
  alexa_device:
    description: Alexa device you want to trigger
    example: 'media_player.bedroom_echo'
  suppress_confirmation:
    description: Set true if you want to suppress 'okay' confirmation
    example: 'true'
sequence:
  - action: input_text.set_value
    target:
      entity_id: input_text.alexa_actionable_notification
    data_template:
      value: '{"text": "{{ text }}", "event": "{{ event_id }}", "suppress_confirmation": "{{ suppress_confirmation }}"}'
  - action: media_player.play_media
    target:
      entity_id: "{{ alexa_device }}"
    data_template:
      media_content_type: skill
      media_content_id: <Skill ID>
  - wait_for_trigger:
      - event_type: alexa_actionable_notification
        event_data:
          event_id: "{{ event_id }}"
        trigger: event
    timeout:
      hours: 0
      minutes: 0
      seconds: 30
      milliseconds: 0
mode: queued
max: 10
icon: phu:amazon-logo
```
</details>

Using Alexa Devices:

Note: Replace `<Skill invocation name>` with your skill's invocation name (Example: actionable notifications)
<details><summary>Click to expand</summary>

```yaml
alias: "Alexa Devices: Actionable Notification"
description: Activates an actionable notification on a specific Echo device
fields:
  text:
    description: The text you would like alexa to speak.
    example: What would you like the thermostat set to?
  event_id:
    description: Correlation ID for event responses
    example: ask_for_temperature
  alexa_device:
    description: Alexa device you want to trigger
    example: media_player.last_alexa
  suppress_confirmation:
    description: Set true if you want to suppress 'okay' confirmation
    example: "true"
sequence:
  - entity_id: input_text.alexa_actionable_notification
    data_template:
      entity_id: input_text.alexa_actionable_notification
      value: "{\"text\": \"{{ text }}\", \"event\": \"{{ event_id }}\" }"
    action: input_text.set_value
  - action: alexa_devices.send_text_command
    metadata: {}
    data:
      text_command: open <Skill invocation name>
      device_id: "{{ device_id(alexa_device) }}"
  - wait_for_trigger:
      - event_type: alexa_actionable_notification
        event_data:
          event_id: "{{ event_id }}"
        trigger: event
    timeout:
      hours: 0
      minutes: 0
      seconds: 30
      milliseconds: 0
mode: queued
max: 10
icon: phu:amazon-logo
```
</details>

Use the *Developer Tools* to reload *SCRIPTS*.

# Checking success

## Round-tripping

Open two windows of the _**Developer Tools**_ side by side, one for the request, one for the response.

In **_Developer Tools > SERVICES > GO TO YAML MODE_** enter:

```yaml
service: script.activate_alexa_actionable_notification
data:
  text: "Yes or no?"
  event_id: "alexa_actionable_notification_test"
  alexa_device: media_player.<Your Media Player>
```

* Do translations.
* Insert your media Player ID.

In **_Developer Tools > EVENTS_** listen to the event `alexa_actionable_notification`. Hit the `CALL SERVICE` button. 

<img width="629" alt="Screenshot of request" src="https://user-images.githubusercontent.com/1227339/210271153-021c6056-73ae-441c-8672-6aed33811d95.png">

<img width="611" alt="Screenshot of response" src="https://user-images.githubusercontent.com/1227339/210271400-8d0b975d-f051-4eb3-86b4-ffc511e7b2ce.png">

Your echo device should ask the given question and wait for your answer. You successfully reached skill and device and the answer successfully took the opposite direction.

Observe how the response contains the `event_id` of the request. As a takeaway notice, how this is the place to debug the structure of the data within the event.

## Troubleshooting

If you hear nothing or you don't receive the expected response, check your setup.

* Is the skill listed within your Alexa App on your Smartphone?
* Is the volume up?
* Did you connect your device and not to a device of your wife's or husband's account?
* Did you provide the right ID of your skill?
* In the developer console check the Analytics of your skill. (Utterances count up with some latency.)

## End-to-end testing

We already got close to end-to-end testing. To do real world end-to-end testing, we need a minimal application to run. This is covered by the hello world application in the next step.

***

Head to the next step: [Hello World](./Hello-World)

***