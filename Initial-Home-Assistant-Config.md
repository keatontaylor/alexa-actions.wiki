# Prerequisites

You did check [Prerequisites](./Prerequisites)

# Creating the `input_text` entity

Make sure to install it i.e. into `/config/configuration.yaml`. 

```
input_text:
  alexa_actionable_notification:
    name: Alexa Actionable Notification Holder
    max: 255
    initial: '{"text": "This is a test of the alexa actionable notifications skill. Did it work?", "event": "actionable.skill.test"}'
```

* Translate the text to your language to get a smooth experience.
* Use the **_Developer Tools_** to reload *INPUT TEXTS*.

# Checking success 

Go to _**Settings > Devices & Services > Entities**_ and search for it.

<img width="726" alt="Screenshot 2023-01-01 at 12 53 27" src="https://user-images.githubusercontent.com/1227339/210169797-323eaaf2-c6f6-4291-b05a-1553db6da5f5.png">


***

Head to the next step: [Alexa Talking to Home Assistant (The Skill)](./Alexa-Talking-to-Home-Assistant-(The-Skill))

***
