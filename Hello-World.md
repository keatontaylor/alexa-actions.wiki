# Goals

Now let's do some hello world stuff. This addresses several targets at once:

* We need a minimal setup, to do some end-to-end testing.
* We get the basic ideas how to run a minimal case.
* We address some additional requirements of real world applications.

# Prerequisites

The script [`activate_alexa_actionable_notification`](./Home-Assistant-Talking-to-Alexa-(The-Script)) is installed and the system is well configured.

You have the ID of your media player at hand (i.e. an Echo device) to set into `media_player.<YOUR MEDIA PLAYER>` within the following templates. In doubt go to _**Developer Tools > STATES**_ and search for it.

<img width="536" alt="Screenshot of a search for media players" src="https://user-images.githubusercontent.com/1227339/210237728-f59aca47-1ef4-43b4-81b1-05b94984c67b.png">

# Home Assistant Native Style

## Setting up the inputs

To `/config/configuration.yaml` we add a button for to trigger the question and two text fields to display the response.

```
input_button:
  hello_world_trigger:
    name: Yes or no?

input_text:
  hello_world_response_type:
    name: hello world response type 
  hello_world_response:
    name: hello world response
```

* Translate `Yes or no?` to your language.
* Save the file.
* Use the *Developer Tools* to reload *INPUT BUTTONS* and *INPUT TEXTS*.

## Setting up the dashboard

<img width="516" alt="Screenshot displaying the inputs" src="https://user-images.githubusercontent.com/1227339/210106207-cdef0309-43a8-4808-8f4f-0666c12a3cb2.png">

```
    cards:
      - type: entities
        title: Hello World
        entities:
          - input_button.hello_world_trigger
          - input_text.hello_world_response_type
          - input_text.hello_world_response
```

## Setting up the automations

We wire it all up by adding automations to `/config/automations.yaml`. We need at least one for the question and one for the response.

### Sending the question

```
- id: '1672409289559'
  alias: Hello World Question
  trigger:
  - platform: state
    entity_id: input_button.hello_world_trigger
  action:
  - service: script.activate_alexa_actionable_notification
    data:
      text: Yes or no?
      event_id: hello_world
      alexa_device: media_player.<YOUR MEDIA PLAYER>
```

* Set `alexa_device` to the ID of `<YOUR MEDIA PLAYER>`.
* Translate `Yes or no?` to match the *yes* and *no* *intents* of the interaction model of your Alexa skill. 

### Receiving the response

```
- id: '1672413097885'
  alias: Hello World Response
  trigger:
  - platform: event
    event_type: alexa_actionable_notification
    event_data:
      event_id: hello_world
  variables:
    response_type: "{{ trigger.event.data.event_response_type }}"
    response: "{{ trigger.event.data.event_response }}"
  action:
  - service: input_text.set_value
    data:
      value: "{{ response_type }}"
    target:
      entity_id: input_text.hello_world_response_type
  - service: input_text.set_value
    data:
      value: "{{ response }}"
    target:
      entity_id: input_text.hello_world_response
```

* Save the file.
* Use the *Developer Tools* to reload *AUTOMATIONS*.

The main take aways are the two paths to access the data of your response. Also observe how question and response are related by the `event_id`, that you can freely choose.

## Checking Success

Hit `PRESS` to trigger the tests. Your echo device should ask you the question and receiving your answer. If you hear nothing, check your setup so far. 

### Troubleshooting

* Is the skill listed within your Alexa App on your Smartphone?
* Is the volume up?
* Did you connect your device and not to a device of your wife's or husband's account?
* Did you provide the right ID of your skill?
* In the developer console check the Analytics of your skill. (Utterances count up with some latency.)

## Testing

### Successful responses for yes and no

<img width="516" alt="Screenshot of a successful yes response" src="https://user-images.githubusercontent.com/1227339/210108070-3b0fd8ac-8311-4dc9-a920-8446196ece52.png">

<img width="513" alt="Screenshot of a successful no response" src="https://user-images.githubusercontent.com/1227339/210108140-2f347cc4-227b-4180-9f08-14b6c1f30741.png">

### When things go wrong

The user may not act as we expect him to do. Instead of the response types `ResponseYes` or `ResponseNo` we may also receive a response of the type `ResponseString` or something else. Still our little `hello world` example is not prepared for the real world.

<img width="515" alt="Screenshot showing an unexpected response" src="https://user-images.githubusercontent.com/1227339/210111809-a8b7869c-7434-4517-b75f-ab3da72d6dea.png">

There are multiple approaches to solve this. You may even rework the interaction model of the Alexa skill. The most simple solution is to filter the expected response types. 

## Getting real world

### Event filtering

Let's extend the script `Hello World Response` accordingly. We specify two different events. Each one catches one response type. All other types are just ignored.

### Action routing

We apply a `choose` switch to route to different actions depending upon the type. This kind of duplicates the filtering (and we may go with one of the two options only). For reason of this duplication the `default` action should never be reached.

### Sending spoken feedback

We do this by sending notifications via the Alexa Media Player.

```
- id: '1672413097885'
  alias: Hello World Response
  trigger:
  - platform: event
    event_type: alexa_actionable_notification
    event_data:
      event_id: hello_world
      event_response_type: ResponseYes
  - platform: event
    event_type: alexa_actionable_notification
    event_data:
      event_id: hello_world
      event_response_type: ResponseNo
  variables:
    response_type: '{{ trigger.event.data.event_response_type }}'
    response: '{{ trigger.event.data.event_response }}'
    device: media_player.<YOUR MEDIA PLAYER>
  action:
  - service: input_text.set_value
    data:
      value: '{{ response_type }}'
    target:
      entity_id: input_text.hello_world_response_type
  - service: input_text.set_value
    data:
      value: '{{ response }}'
    target:
      entity_id: input_text.hello_world_response
  - choose:
    - conditions: '{{ response_type == "ResponseNo" }}'
      sequence:
      - service: notify.alexa_media
        data:
          message: You said no
          target:  '{{ device }}'
    - conditions: '{{ response_type == "ResponseYes" }}'
      sequence:
      - service: notify.alexa_media
        data:
          message: You said yes
          target:  '{{ device }}'
    default:
    - service: notify.alexa_media
      data:
        message: Oops, this should never happen. Check your scripts!
        target: '{{ device }}'
```

* Update the `device` variable with the ID of `<YOUR MEDIA PLAYER>`.
* Do translations.
* Save the file.
* Use the *Developer Tools* to reload *AUTOMATIONS*.

## Improve it yourself

The best user experience may be to get a spoken warning, when things go wrong. This does strongly depend upon your use case. To do so you could go without event filtering while using the default action to deal with unexpected responses.

## Finally

Automations for responses tend to become complex quite quickly. You may want to use multiple automations instead, one per action. We will take this approach for *Hello world in Node Red style*.

Obviously `hello_world` is not a very distinctive namespace. It is used for educational purposes only. You should choose a smarter system of namespaces for your real word applications.

# Node Red Style

TODO


***

Head to the next step: [Examples](./Examples)

***