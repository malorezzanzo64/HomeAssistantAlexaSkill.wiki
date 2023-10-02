# Creating an Home Assistant entity

This entity is needed by the skill to retrieve the text the Echo device has to say, the slot values already known, the event id and the event name

It can be used a template sensor in `/config/configuration.yaml`:

```yaml


input_text:
  alexa_event:
    name: Alexa Event
    max: 255
    initial: "alexa_event"

  alexa_event_slots:
    name: Alexa Event Slots
    max: 255
    initial: "{}"

  alexa_event_text:
    name: Alexa Event Text
    max: 255
    initial: ""

  alexa_event_id:
    name: Alexa Event ID
    initial: "voice_request"

  alexa_date:
    name: alexa_date
    initial: ""

```

* Translate the entity name to your language to get a smooth experience.
* Use the **_Developer Tools_** to reload *TEMPLATE ENTITIES*.

# Checking success 


Go to _**Developer Tools > STATES**_ and search for it.

![Screenshot of search for the entity](https://user-images.githubusercontent.com/96385154/211687727-9b7a3bde-800f-407c-9466-7172e91637d9.png)


***

Head to the next step: [Alexa Talking to Home Assistant (The Skill)](./Alexa-Talking-to-Home-Assistant-(The-Skill))

***
