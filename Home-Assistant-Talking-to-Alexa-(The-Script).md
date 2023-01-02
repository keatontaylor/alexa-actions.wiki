# Prerequisites

You have [created a Custom Skill](./Alexa-Talking-to-Home-Assistant-(The-Skill)). Have the ID of the skill at hand. You can find this on the [Alexa Developer Console](https://developer.amazon.com/alexa/console/ask) by clicking "Copy Skill ID" on the skill you created.

![Screenshot of the skills overview with the copy skill ID button](https://user-images.githubusercontent.com/1227339/210135148-1481bdd4-3d45-448a-976e-ddd6684cb1df.png)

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

To do end-to-end testing, we need a minimal application. This is covered by the hello world application in the next step.

***

Head to the next step: [Hello World](./Hello-World)

***