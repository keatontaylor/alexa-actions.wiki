# Prerequisite

To get actionable notifications working you'll need to install the [Alexa Media Player](https://github.com/custom-components/alexa_media_player) custom component via [HACS](https://hacs.xyz)

# Creating the `input_text` entity

Make sure to install it, i.e. into `/config/configuration.yaml`. 

```
input_text:
  alexa_actionable_notification:
    name: Alexa Actionable Notification Holder
    max: 255
    initial: '{"text": "This is a test of the alexa actions custom skill. Did it work?", "event": "actionable.skill.test"}'
```

**Note:** If you are using a different language, change the text here too other wise the skill might not be able to run the first time.

Use the `Developer Tools` to reload the configuration.

Head to the next step: [The Skill - Alexa talking to Home Assistant](./The-Skill---Alexa-talking-to-Home-Assistant)
