# Goals 

A tiny configuration required to be done first.

* edit
* check

# Prerequisites

You know the general [Prerequisites (step 1)](./Prerequisites).

# Creating the `input_text` entities

These entity are needed by the skill to retrieve the text the Echo device has to say, the slot values already known, the event id and the event name that it has to publish to.

When creating your text helpers you have two choices, using the visual interface provided by home assistant or editing the `configuration.yaml` file of home assistant. Both will work, choose what you feel more comfortable with.

## Visual interface
**Note:** Using the visual interface won't allow you to set a initial value for the text helper. It shouldn't be an issue but if any issue happens you can start by looking if there is any value in the helper.

Some extra details and notes:
* Translate the text to your language to get a smooth experience.
* Use the **_Developer Tools_** to reload *INPUT TEXTS*.

With your home assistant instance open:
* Go to `Settings`
* Select `Devices & Services`
* In the top navigation bar click in `Helpers`
* Create the new text helpers
* Save the new text helpers

## In the `configuration.yaml` file
Make sure to install it i.e. into `/config/configuration.yaml`. 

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

# Checking success 

Go to _**Developer Tools > STATES**_ and search for it.
![Strumenti per sviluppatori – Home Assistant](https://github.com/malorezzanzo64/HomeAssistantAlexaSkill/assets/96385154/6e76db5c-cfed-4c24-8c70-c7159110cd64)

***

Head to the next step: [Alexa Talking to Home Assistant (The Skill)](./Alexa-Talking-to-Home-Assistant-(The-Skill))

***