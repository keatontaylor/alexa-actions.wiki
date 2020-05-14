# Automation Examples

### How to setup using NodeRed
<details>
<summary>Expand - Node-Red</summary>
<p>

```
[{"id":"199d957b.96283b","type":"api-call-service","z":"4d55f1dc.9aa0e","name":"Ask","server":"a1d3d58d.9fd3d8","version":1,"debugenabled":false,"service_domain":"script","service":"activate_alexa_actionable_notification","entityId":"","data":"{\"text\":\"Place a Question Here\",\"event_id\":\"actionable_notification_event_name\",\"alexa_device\":\"media_player.which_alexa_device_you_want_to_talk\"}","dataType":"json","mergecontext":"","output_location":"","output_location_type":"none","mustacheAltTags":false,"x":1390,"y":220,"wires":[[]]},{"id":"a1d3d58d.9fd3d8","type":"server","z":"","name":"Home Assistant","legacy":false,"addon":true,"rejectUnauthorizedCerts":true,"ha_boolean":"y|yes|true|on|home|open","connectionDelay":true,"cacheJson":true}]
```
</p>
</details>  



### Asking when no one is home if the lights should be turned off
<details>
<summary>Expand - YAML</summary>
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
<summary>Expand - YAML</summary>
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


### Checks if garage is open past a certain time and asks if you want to close it
<details>
<summary>Expand - NodeRed</summary>
<p>

```
* This is Node-RED code only. *
* You will have to go thru and change the entities to your entity and your alexa devices. *
* If you don't know how to import this please look at the following picture. *
```
> ![](https://i.imgur.com/vClZxsc.png)

What it looks like:
> ![](https://i.imgur.com/VLYA8xR.png)
```
[
  {
    "id": "814e868e.8643e8",
    "type": "api-current-state",
    "z": "e8fe01ef.ddafd",
    "name": "Is Garage Open?",
    "server": "cf2d0f67.b78c5",
    "version": 1,
    "outputs": 2,
    "halt_if": "open",
    "halt_if_type": "str",
    "halt_if_compare": "is",
    "override_topic": false,
    "entity_id": "cover.XXX",
    "state_type": "str",
    "state_location": "payload",
    "override_payload": "msg",
    "entity_location": "data",
    "override_data": "msg",
    "blockInputOverrides": false,
    "x": 370,
    "y": 980,
    "wires": [
      [
        "c75a939f.03be2"
      ],
      [
        
      ]
    ]
  },
  {
    "id": "c75a939f.03be2",
    "type": "api-call-service",
    "z": "e8fe01ef.ddafd",
    "name": "Alexa Actionable Notification - Garage Door OPEN",
    "server": "9f230d2c.1e00d",
    "version": 1,
    "debugenabled": false,
    "service_domain": "script",
    "service": "activate_alexa_actionable_notification",
    "entityId": "",
    "data": "{\"text\":\"Its getting late and the garage is still open. Would you like me to close it?\",\"event_id\":\"actionable_notification_garage\",\"alexa_device\":\"media_player.XXX\"}",
    "dataType": "json",
    "mergecontext": "",
    "output_location": "",
    "output_location_type": "none",
    "mustacheAltTags": false,
    "x": 670,
    "y": 980,
    "wires": [
      [
        
      ]
    ]
  },
  {
    "id": "b9d02bff.ce6b78",
    "type": "inject",
    "z": "e8fe01ef.ddafd",
    "name": "",
    "topic": "",
    "payload": "true",
    "payloadType": "bool",
    "repeat": "",
    "crontab": "42 19 * * *",
    "once": false,
    "onceDelay": 0.1,
    "x": 190,
    "y": 980,
    "wires": [
      [
        "814e868e.8643e8"
      ]
    ]
  },
  {
    "id": "860afd08.a3407",
    "type": "server-events",
    "z": "e8fe01ef.ddafd",
    "name": "Alexa Notification Response",
    "server": "cf2d0f67.b78c5",
    "event_type": "alexa_actionable_notification",
    "exposeToHomeAssistant": false,
    "haConfig": [
      {
        "property": "name",
        "value": ""
      },
      {
        "property": "icon",
        "value": ""
      }
    ],
    "x": 240,
    "y": 1060,
    "wires": [
      [
        "8a0f7438.839f98"
      ]
    ]
  },
  {
    "id": "8a0f7438.839f98",
    "type": "switch",
    "z": "e8fe01ef.ddafd",
    "name": "Notification Check",
    "property": "payload.event.event_id",
    "propertyType": "msg",
    "rules": [
      {
        "t": "eq",
        "v": "actionable_notification_garage",
        "vt": "str"
      }
    ],
    "checkall": "true",
    "repair": false,
    "outputs": 1,
    "x": 490,
    "y": 1060,
    "wires": [
      [
        "d22117bc.771038"
      ]
    ]
  },
  {
    "id": "d22117bc.771038",
    "type": "switch",
    "z": "e8fe01ef.ddafd",
    "name": "Notification Response",
    "property": "payload.event.event_response",
    "propertyType": "msg",
    "rules": [
      {
        "t": "eq",
        "v": "ResponseYes",
        "vt": "str"
      },
      {
        "t": "eq",
        "v": "ResponseNo",
        "vt": "str"
      },
      {
        "t": "eq",
        "v": "ResponseNone",
        "vt": "str"
      }
    ],
    "checkall": "true",
    "repair": false,
    "outputs": 3,
    "x": 720,
    "y": 1060,
    "wires": [
      [
        "9edfcb8e.442888"
      ],
      [
        
      ],
      [
        "9edfcb8e.442888"
      ]
    ]
  },
  {
    "id": "9edfcb8e.442888",
    "type": "api-call-service",
    "z": "e8fe01ef.ddafd",
    "name": "Garage Door - Close",
    "server": "cf2d0f67.b78c5",
    "version": 1,
    "debugenabled": false,
    "service_domain": "cover",
    "service": "close_cover",
    "entityId": "cover.XXX",
    "data": "",
    "dataType": "json",
    "mergecontext": "",
    "output_location": "",
    "output_location_type": "none",
    "mustacheAltTags": false,
    "x": 960,
    "y": 1060,
    "wires": [
      [
        
      ]
    ]
  },
  {
    "id": "cf2d0f67.b78c5",
    "type": "server",
    "z": "",
    "name": "Home Assistant"
  },
  {
    "id": "9f230d2c.1e00d",
    "type": "server",
    "z": "",
    "name": "Home Assistant",
    "legacy": false,
    "addon": true,
    "rejectUnauthorizedCerts": true,
    "ha_boolean": "y|yes|true|on|home|open",
    "connectionDelay": false,
    "cacheJson": true
  }
]
```
</p>
</details>
<details>
<summary>Expand - YAML</summary>
<p>

```
automation:
  - alias: Garage door opened at 9pm.
    trigger:
      platform: time
      # Military time format. This trigger will fire at 9pm
      at: "21:00:00"

    action:
      - service: script.activate_alexa_actionable_notification
        data_template:
          text: 'Its getting late and the garage is still open. Would you like me to close it?'
          event_id: 'actionable_notification_garage'
          alexa_device: 'media_player.living_room_echo'
   
  - alias: Yes response to alexa_cooling_set_sleep.
    trigger:
      platform: event
      event_type: alexa_actionable_notificaiton
      event_data:
        event_id: actionable_notification_garage
        event_response: ResponseYes

    action:
      - service: cover.close_cover
        entity_id: cover.garage_door
```
</p>
</details>

### Cooling temperature set too high when going to sleep
<details>
<summary>Expand - YAML</summary>
<p>

```
automation:
  - alias: Going to sleep and thermostat not set to 74.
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