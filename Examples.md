# Automation Examples

### Asking when no one is home if the lights should be turned off.
<details>
<summary>Expand</summary>
<p>

```
automation:
  - alias: Turn off the lights if no one responds to at home question
    trigger:
      platform: state
      entity_id: group.people
      to: 'off'
      for:
        minutes: 5

    action:
      - service: script.activate_alexa_actionable_notification
        data_template:
          text: 'Is anyone home?'
          event_id: 'alexa_notification_anyone_home'
          alexa_device: 'media_player.living_room_echo'

  - alias: No response for alexa_notification_anyone_home question 
    trigger:
      platform: event
      event_type: alexa_actionable_notification
      event_data:
        event_id: alexa_notification_anyone_home
        event_response: ResponseNone

    action:
      - service: light.turn_off
        entity_id: group.all_lights
```
</p>
</details>  


### No motion in bedroom for 30 mins ask if the lights should be turned off
<details>
<summary>Expand</summary>
<p>

```
automation:
  - alias: Bedroom lights left on for 30 minutes no motion detected
    trigger:
      platform: state
      entity_id: binary_sensor.bedroom_motion
      to: 'off'
      for:
        minutes: 30

    condition:
      - condition: state
        entity_id: light.bedroom_lights
        state: 'on'

    action:
      - service: script.activate_alexa_actionable_notification
        data_template:
          text: 'Is anyone in the bedroom?'
          event_id: 'alexa_notification_bedroom_occupied'
          alexa_device: 'media_player.bedroom_echo'

  - alias: No response for alexa_notification_bedroom_occupied question 
    trigger:
      platform: event
      event_type: alexa_actionable_notification
      event_data:
        event_id: alexa_notification_bedroom_occupied
        event_response: ResponseNo
    action:
      - service: light.turn_off
        entity_id: group.all_lights
```
</p>
</details>  


### Lock Door If Unlocked After A Certain Time
<details>
<summary>Expand</summary>
<p>

```
- id: '1589221519558'
  alias: LockDoor
  description: ''
  trigger:
  - at: 00:00:00
    platform: time
  condition: []
  action:
  - data:
      alexa_device: media_player.upstairs
      event_id: actionable_notification_lock_left_unlocked
      text: test
    service: script.activate_alexa_actionable_notification
- id: '1589222940143'
  alias: Alexa 2
  description: ''
  trigger:
  - event_data:
      event_id: actionable_notification_lock_left_unlocked
      event_responce: ResponceYes
    event_type: alexa_actionable_notification
    platform: event
  condition: []
  action:
  - condition: state
    entity_id: lock.lock
    state: 'on'
```
</p>
</details>

### Cooling temperature set too high when going to sleep
<details>
<summary>Expand</summary>
<p>

```
automation:
    trigger:
      platform: state
      entity_id: group.people_sleep
      to: 'on'
      
    condition:
      - condition: template
        value_template: "{{ states.climate.thermostat.attributes.temperature > 74 }}"
      - condition: state
        entity_id: climate.building_36_technologies_unknown_type_0001_id_0001_mode
        state: 'cool'
        
    action:
      - service: script.activate_alexa_actionable_notification
        data_template:
          text: 'Would you like me to set the thermostat to 74?'
          event_id: 'alexa_cooling_set_sleep'
          alexa_device: 'media_player.bedroom_echo'

  - alias: Yes response to alexa_cooling_set_sleep.
    trigger:
      platform: event
      event_type: alexa_actionable_notificaiton
      event_data:
        event_id: alexa.cooling.sleep.set
        event_response: ResponseYes

    action:
      - service: climate.set_temperature
        entity_id: climate.thermostat
        data: 
          temperature: 74
```
</p>
</details>  