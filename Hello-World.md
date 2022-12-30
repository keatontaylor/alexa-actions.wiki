# Home Assistant Native Style

## Setting up the inputs

To `/config/configuration.yaml` we add a button for to trigger the question and two text fields to display the response:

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


## Setting up the dashboard

<img width="533" alt="Screenshot 2022-12-30 at 20 22 49" src="https://user-images.githubusercontent.com/1227339/210105516-27e6b010-8a4e-4acc-8d19-1e1838a5b129.png">

```
    cards:
      - type: custom:mushroom-title-card
        title: Hello world!
      - type: entities
        entities:
          - entity: input_button.hello_world_trigger
      - type: entities
        entities:
          - entity: input_text.hello_world_response_type
      - type: entities
        entities:
          - input_text.hello_world_response
```

## Setting up the automations

## Testing and conclusions

# Node Red Style
