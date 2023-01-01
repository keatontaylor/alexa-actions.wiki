# Warning: 

Work in progress. Don't link to it yet.

# Prerequisites

You did follow along the [previous steps](./Initial-Home-Assistant-Config).

* Your Amazon developer Account is set up.
* The HACS Alexa Media Player integration is up and running.
* Your Home Assistant system is accessible from outside and you know the URL.
* You decided for a a language aka the local code of Alexa.
* You installed and loaded `input_text.alexa_actionable_notification`.

## Token

Now get acquainted with token creation. You find it within your administrators profile. 

![Screenshot of the token management](https://user-images.githubusercontent.com/1227339/210150362-c8a74b32-45c5-4beb-b925-a55d11e15264.png)

If you want to use account linking instead, you don't need a token.


## Language availability check

Actively check if [there is already an interaction model](https://github.com/keatontaylor/alexa-actions/tree/master/skill-package/interactionModels/custom) for your language. The below screenshot may be outdated.

![Screenshot 2023-01-01 at 14 08 53](https://user-images.githubusercontent.com/1227339/210171599-f6508d21-4618-459a-bd6c-e3f5b53ce98e.png)

### Very important notice:

***

> If there is an interaction model available, you will be able to import it directly. If it is not, choose **en-US** aka **English (US)** during the creation of your skill and <u>NOT your own language</u>. Later on you can do the translation into your language within the _Alexa developer console_.

***

# Creating up the Skill

Navigate to https://developer.amazon.com/alexa/console/ask and login with the same credentials you use for your Alexa devices.

Click the button "Create Skill" in the upper right hand corner.

<img width="672" alt="Screenshot with create button" src="https://user-images.githubusercontent.com/1227339/210171446-df22b4b6-ef11-4120-a2c2-e524b928ad79.png">

## Name, Locale

Enter a skill name.

<img width="694" alt="Screenshot of name input" src="https://user-images.githubusercontent.com/1227339/210171533-188187b5-e090-4f36-b13a-46e62577ef66.png">

***

<img width="677" alt="Screenshot of German selection" src="https://user-images.githubusercontent.com/1227339/210171925-e11983dc-403f-4797-8b4a-882d1392677c.png">

The tutorial will proceed with German as an example for a language not Englisch, not US.

***

Click the button "Next" in the upper right hand corner.

***

## Experience, Model, Hosting service

In the following selections choose "Other" > "Custom" > "Alexa-hosted (Python)". 

<img width="345" alt="Screenshot of Python skill selection" src="https://user-images.githubusercontent.com/1227339/210172237-899429f0-cbb1-4792-a4b6-f97207386e06.png">

***

Finally select your "Hosting region". 

<img width="488" alt="Screenshot of region selection" src="https://user-images.githubusercontent.com/1227339/210172313-d4e60887-b62c-4b1f-a5d1-4ceb533f4b95.png">

***

Click the button "Next" in the upper right hand corner.

***

## Templates

In the "Templates" tab click the button "Import Skill" on the right hand side.

<img width="411" alt="Screenshot of button Import Skill" src="https://user-images.githubusercontent.com/1227339/210173134-955bd13b-3523-416d-b30a-ae2f885f58e6.png">

***

Insert the URL of the Github repository `https://github.com/keatontaylor/alexa-actions.git` and click the "Import" button.

<img width="554" alt="Screenshot of popup with URL inserted" src="https://user-images.githubusercontent.com/1227339/210173322-3ae210dc-46a8-4705-bdd4-d0e5afb5bd7b.png">


