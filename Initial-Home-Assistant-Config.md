To get actionable notifications working you'll need to install the [Alexa Media Player](https://github.com/custom-components/alexa_media_player) custom component via [HACS](https://hacs.xyz)

### Creating the `input_text` entity
```
input_text:
  alexa_actionable_notification:
    name: Alexa Actionable Notification Holder
    max: 255
    initial: '{"text": "This is a test of the alexa actions custom skill. Did it work?", "event": "alexa_actionable_notification_test"}'
```
**Note:** If you are using a different language, change the text here too other wise the skill might not be able to run the first time.

Head to the next step: [Setting up the custom Alexa Skill](./CustomSkill)