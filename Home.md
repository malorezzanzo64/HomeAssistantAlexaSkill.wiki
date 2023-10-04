# Welcome to the Home Assistant - Alexa Skill wiki!

This skill allows to do everything [Alexa Actionable Notifications](https://github.com/keatontaylor/alexa-actions) can do and everything [Home Assistant intents](https://www.home-assistant.io/integrations/alexa.intent/#support-for-launch-requests) can do in one skill.
Moreover, it adds some extra functionality like:
 - customizing the alexa event name;
 - adding alexa slots and slot ids to the event data;
 - adding person id to the event data;


## Examples

### You ask to Home Assistant via Alexa

#### Room Temperature

You: "Ask Home Assistant Alexa Skill what's the temperature in bathroom?"

Alexa: "In bathroom there are 25°C"

#### Person Location

You: "Ask Home Assistant Alexa Skill where John is?"

Alexa: "John is in Spencer Street, 30 minutes drive away from home"

#### Launches Home Assistant scene or script

You: "Tell Home Assistant Alexa Skill I'm watching TV"

Home Assistant: _launches TV watching scene_

Alexa: "OK"

### Home Assistant asks to you via Alexa

#### Cats

Alexa: "Oscar is back. Shall I unlock the cat door?"

You: "Yes"

Alexa: "As you please"


Alexa: "Oscar came inside. Shall I lock the cat door?"

You: "Not yet"

Alexa: "OK. I keep it open."

#### Coffee

Alexa: "Good morning, Peter. It's six o'clock. Shall I prepare the coffee for you now?"

You: "Let me sleep!"

Alexa: "Alright. I'll ask again within 15 minutes."

#### Beer

Alexa: "It's Friday afternoon. Do you want me to chill the beer?"

You: "Yes, please."

Alexa: "Have a nice weekend."

#### Look how simple it is in node red for example:

<img width="568" alt="Hello world with node red" src="https://user-images.githubusercontent.com/1227339/210062608-2cbab636-7426-4c44-b6d8-9332c7ac007d.png">


# Getting Started

Follow these steps in order for best results.
1. [Prerequisites](./Prerequisites)
2. [Initial Configuration](./Initial-Home-Assistant-Configuration)
3. [Alexa Talking to Home Assistant (The Skill)](./Alexa-Talking-to-Home-Assistant-(The-Skill))
4. [Home Assistant Talking to Alexa (The Script)](./Home-Assistant-Talking-to-Alexa-(The-Script))
5. [Hello World](./Hello-World)