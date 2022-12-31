# Prerequisites

The script [`activate_alexa_actionable_notification`](./Home-Assistant-Talking-to-Alexa-(The-Script)) is installed and the system is well configured.

You have the ID of your media player at hand (i.e. an Echo device) to set into `media_player.<YOUR MEDIA PLAYER>` within the following templates. You find it within the entities.

<img width="759" alt="Screenshot of a search for media players" src="https://user-images.githubusercontent.com/1227339/210134432-4a2335d0-656e-4a38-bd3e-ce12b2d4fc71.png">

# Home Assistant Native Style

## Setting up the inputs

To `/config/configuration.yaml` we add a button for to trigger the question and two text fields to display the response.

* Translate `Yes or no?` to your language.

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

Use the *Developer Tools* to reload *INPUT BUTTONS* and *INPUT TEXTS*.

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

* Set `alexa_device` to the ID of `<YOUR MEDIA PLAYER>`.
* Translate `Yes or no?` to match the *yes* and *no* *intents* of the interaction model of your Alexa skill. 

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

Use the *Developer Tools* to reload *AUTOMATIONS*.

The main take away are the two paths to access the data of your response. Also observe how question and response are related by the `event_id`, that you can freely choose.

## Testing

### Successful responses for yes and no

<img width="516" alt="Screenshot of a successful yes response" src="https://user-images.githubusercontent.com/1227339/210108070-3b0fd8ac-8311-4dc9-a920-8446196ece52.png">

<img width="513" alt="Screenshot of a successful no response" src="https://user-images.githubusercontent.com/1227339/210108140-2f347cc4-227b-4180-9f08-14b6c1f30741.png">

### When things go wrong

The user may not act as we expect him to do. Instead of the response types `ResponseYes` or `ResponseNo` we may also receive a response of the type `ResponseString` or something else. Still our little `hello world` example is not prepared for the real world.

<img width="515" alt="Screenshot showing an unexpected response" src="https://user-images.githubusercontent.com/1227339/210111809-a8b7869c-7434-4517-b75f-ab3da72d6dea.png">

There are multiple approaches to solve this. You may even rework the interaction model of the Alexa skill. The most simple solution is to filter the expected response types. 

## Wrapping it up

Let's extend the script accordingly. We specify two different events. Each one matches one dedicated event response type. All other event types are just ignored.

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

Use the *Developer Tools* to reload *AUTOMATIONS*.

## Finally

Obviously `hello_world` is not a very distinctive namespace. It is used for educational purposes only. You should choose a smarter system of namespaces for your real word applications.

# Node Red Style

TODO


***

Head to the next step: [Examples](./Examples)

***