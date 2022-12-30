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

## Testing and conclusions

# Node Red Style
