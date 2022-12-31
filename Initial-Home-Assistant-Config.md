# Prerequisites

You did follow the previous step [Prerequisites](./Prerequisites)

# Creating the `input_text` entity

Make sure to install it i.e. into `/config/configuration.yaml`. 

```
input_text:
  alexa_actionable_notification:
    name: Alexa Actionable Notification Holder
    max: 255
    initial: '{"text": "This is a test of the alexa actionable notifications skill. Did it work?", "event": "actionable.skill.test"}'
```

Translate the text to your language to get a smooth experience.

Use the *Developer Tools* to reload *INPUT TEXTS*.

***

Head to the next step: [Alexa Talking to Home Assistant (The Skill)](./Alexa-Talking-to-Home-Assistant-(The-Skill))

***
