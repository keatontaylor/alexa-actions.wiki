# Configuring Home Assistant
With the latest version of the Alexa Media Player installed, we can move onto the next step of setting up the script and input_text in Home Assistant that will allow these actionable notifications to function properly.

### Creating the input_text entity
```
input_text:
  alexa_actionable_notification:
    name: Alexa Actionable Notification Holder
    max: 255
    initial: '{"text": "This is a test of the alexa actions custom skill. Did it work?", "event": "actionable.skill.test"}'
```

The above config will add the entity needed for the custom component to grab from Home Assistant what you would like it to say.

### Creating the Script
Add the following script to your home assistant configuration. 

```
script:
  activate_alexa_actionable_notification:
    description: 'Activates an actionable notification on a specific echo device'
    fields:
      text:
        description: 'The text you would like alexa to speak.'
      event_id:
        description: 'Correlation ID for event responses'
      alexa_device: 
        description: 'Alexa device you want to trigger'
    sequence:
      - service: input_text.set_value
        data_template:
          entity_id: input_text.alexa_actionable_notification
          value: '{"text": "{{ text }}", "event": "{{ event_id }}"}'
      - service: media_player.play_media
        data_template:
          entity_id: "{{ alexa_device }}"
          media_content_type: skill
          media_content_id: <your skill id>
```

You will need to replace <your skill id> with the skill id from the custom skill you created in the previous step.