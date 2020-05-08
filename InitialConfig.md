# Initial Home Assistant Config
To get actionable notifications working you'll need to install the [Alexa Media Player](https://github.com/custom-components/alexa_media_player) custom component via [HACS](https://hacs.xyz)

### Adding home assistant config.

### Creating the input_text entity
```
input_text:
  alexa_actionable_notification:
    name: Alexa Actionable Notification Holder
    max: 255
    initial: '{"text": "This is a test of the alexa actions custom skill. Did it work?", "event": "actionable.skill.test"}'
```

Once this entity is created head over to the next step of creating the custom skill.