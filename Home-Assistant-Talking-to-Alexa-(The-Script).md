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

The following steps and examples are using this script to connect to Alexa. Make sure to install it i.e. into `/config/scripts.yaml`. Replace `<Your Skill ID>` with your skills ID.

```
activate_alexa_actionable_notification:
  description: 'Activates an actionable notification on a specific echo device'
  fields:
    text:
      description: 'The text you would like alexa to speak.'
      example: 'What would you like the thermostat set to?'
    event_id:
      description: 'Correlation ID for event responses'
      example: 'ask_for_temperature'
    alexa_device: 
      description: 'Alexa device you want to trigger'
      example: 'media_player.bedroom_echo'
  sequence:
    - service: input_text.set_value
      data:
        entity_id: input_text.alexa_actionable_notification
        value: '{"text": "{{ text }}", "event": "{{ event_id }}"}'
    - service: media_player.play_media
      data:
        media_content_type: skill
        media_content_id: <Your Skill ID>
      target:
        entity_id: "{{ alexa_device }}"
```

Use the *Developer Tools* to reload *SCRIPTS*.

# Checking success

## Talking to Alexa

Go to **_Developer Tools > SERVICES > GO TO YAML MODE_** and enter:

```
service: script.activate_alexa_actionable_notification
data:
  text: This is a test
  alexa_device: media_player.<Your Media Player>
```

* Do translations.
* Insert your media Player ID.

<img width="563" alt="Screenshot 2023-01-02 at 17 03 31" src="https://user-images.githubusercontent.com/1227339/210255274-40745e6a-150c-4722-abb4-48438ec12650.png">

Hit the `CALL SERVICE` button. Your echo device should speak the given sentence to you. You successfully reached skill and device. If you hear nothing, check your setup so far.

### Troubleshooting

* Is the skill listed within your Alexa App on your Smartphone?
* Is the volume up?
* Did you connect your device and not to a device of your wife's or husband's account?
* Did you provide the right ID of your skill?
* In the developer console check the Analytics of your skill. (Utterances count up with some latency.)

## Receiving the event

We didn't sent an `event_id` on purpose, not to make the Echo device waiting for an answer. To do end-to-end testing, we need a minimal application, that can also receive the event. This is covered by the hello world application in the next step.

***

Head to the next step: [Hello World](./Hello-World)

***