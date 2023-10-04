# Goals

* install the script
* configure the script
* check the connection

# Prerequisites

You have [created a Custom Skill](./Alexa-Talking-to-Home-Assistant-(The-Skill)). Have the ID of the skill at hand. You can find this on the [Alexa Developer Console](https://developer.amazon.com/alexa/console/ask) by clicking "Copy Skill ID" on the skill you created.

![Screenshot of the skills overview with the copy skill ID button](https://github.com/malorezzanzo64/HomeAssistantAlexaSkill/assets/96385154/b688720c-1bc0-4b4d-9a11-c8a9e4d5a41b)

You have the ID of your media player at hand (i.e. an Echo device) to set into `media_player.<Your Media Player>` for testing. In doubt go to _**Developer Tools > STATES**_ and search for it.

<img width="536" alt="Screenshot of a search for media players" src="https://user-images.githubusercontent.com/1227339/210237728-f59aca47-1ef4-43b4-81b1-05b94984c67b.png">

# Installing the script

The following steps and examples are using this script to connect to Alexa. Make sure to install it i.e. into `/config/scripts.yaml`. Replace `<Your Skill ID>` with your skills ID.

```yaml
    launch_home_assistant_alexa_skill:
      description: Activates an actionable notification on a specific echo device
      fields:
        text:
          description: The text you would like alexa to speak.
          example: What would you like the thermostat set to?
        id:
          description: Correlation ID for event responses
          example: ask_for_temperature
        event:
          description: Event name. Defaults to alexa_event
          example: alexa_event
        alexa_device:
          description: Alexa device you want to trigger
          example: media_player.bedroom_echo
        slot:
          description: Slots in JSON to send to the skill. Defaults to {}
          example: {}
      sequence:
      - variables:
          event: '{{event | default("alexa_event")}}'
      - service: input_text.set_value
        data:
          value: '{{event}}'
        target:
          entity_id: input_text.alexa_event
      - service: input_text.set_value
        data:
          value: '{{text}}'
        target:
          entity_id: input_text.alexa_event_text
      - service: input_text.set_value
        data:
          value: '{{id}}'
        target:
          entity_id: input_text.alexa_event_id
      - service: input_text.set_value
        data:
          value: '{{slot | default({}, true)}}'
        target:
          entity_id: input_text.alexa_event_slots
      - service: media_player.play_media
        data:
          entity_id: '{{ alexa_device }}'
          media_content_type: skill
          media_content_id: <Your Skill ID>
      alias: 'Alexa: Launch Home Assistant skill'
      trace:
        stored_traces: 20
      mode: queued
      max: 50
      icon: mdi:speaker-message
```

Use the *Developer Tools* to reload *SCRIPTS*.

# Checking success

## Round-tripping

Open two windows of the _**Developer Tools**_ side by side, one for the request, one for the response.

In **_Developer Tools > SERVICES > GO TO YAML MODE_** enter:

```yaml
service: script.launch_home_assistant_alexa_skill
data:
  text: Yes or no?
  id: actionable_notification_salone_selection
  event: alexa_test
  alexa_device: media_player.<Your Media Player>
```

* Do translations.
* Insert your media Player ID.

In **_Developer Tools > EVENTS_** listen to the event `alexa_test`. Hit the `CALL SERVICE` button. 

![Screenshot of request](https://github.com/malorezzanzo64/HomeAssistantAlexaSkill/assets/96385154/7fde4987-cf90-4cfa-a12c-bc4df8b055ff)

![Screenshot of response](https://github.com/malorezzanzo64/HomeAssistantAlexaSkill/assets/96385154/a7a5417c-1201-4136-97d1-24ec202bef98)

Your echo device should ask the given question and wait for your answer. You successfully reached skill and device and the answer successfully took the opposite direction.

Observe how the event to listen is `alexa_test` because we set it in the request, otherwise it is `alexa_event` by default. As a takeaway notice, how this is the place to debug the structure of the data within the event.

## Troubleshooting

If you hear nothing or you don't receive the expected response, check your setup.

* Is the skill listed within your Alexa App on your Smartphone?
* Is the volume up?
* Did you connect your device and not to a device of your wife's or husband's account?
* Did you provide the right ID of your skill?
* In the developer console check the Analytics of your skill. (Utterances count up with some latency.)

## End-to-end testing

We already got close to end-to-end testing. To do real world end-to-end testing, we need a minimal application to run. This is covered by the hello world application in the next step.

***

Head to the next step: [Hello World](./Hello-World)

***