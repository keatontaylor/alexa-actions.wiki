# Goals 

A tiny configuration required to be done first.

* edit
* check

# Prerequisites

You know the general [Prerequisites (step 1)](./Prerequisites).

# Creating the `input_text` entity

Make sure to install it i.e. into `/config/configuration.yaml`. 

```yaml
input_text:
  alexa_actionable_notification:
    name: Alexa Actionable Notification Holder
    max: 255
    initial: '{"text": "This is a test of the alexa actionable notifications skill. Did it work?", "event": "actionable.skill.test"}'
```

* Translate the text to your language to get a smooth experience.
* Use the **_Developer Tools_** to reload *INPUT TEXTS*.

# Checking success 

Go to _**Developer Tools > STATES**_ and search for it.

<img width="713" alt="Screenshot of search for the entity" src="https://user-images.githubusercontent.com/1227339/210170494-7fcc6602-96ba-4544-a85e-82b311df54d7.png">

***

Head to the next step: [Alexa Talking to Home Assistant (The Skill)](./Alexa-Talking-to-Home-Assistant-(The-Skill))

***
