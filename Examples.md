# Automation Examples

### Asking when no one is home if the lights should be turned off.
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
        data:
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