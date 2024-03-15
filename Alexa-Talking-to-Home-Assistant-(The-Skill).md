# Goals

* Import the skill
* Configure the skill
* Check the connection

You will use an automatic import directly from GitHub. Screenshots show it step by step.

# Prerequisites

You did follow along the [previous steps](./Initial-Home-Assistant-Configuration).

* Your Amazon developer Account is set up.
* The HACS Alexa Media Player integration is up and running.
* Your Home Assistant system is accessible from outside and you know the URL.
* You decided for a language aka the local code of Alexa.
* You created and loaded `input_text.alexa_actionable_notification`.

## Token

Now get acquainted with token creation. You find it within your administrators profile. 

![Screenshot of the token management](https://user-images.githubusercontent.com/1227339/210150362-c8a74b32-45c5-4beb-b925-a55d11e15264.png)

If you want to use account linking instead, you don't need a token.


## Language availability check

Actively check if [there is already an interaction model](https://github.com/keatontaylor/alexa-actions/tree/master/skill-package/interactionModels/custom) for your language. The below screenshot may be outdated.

![Screenshot 2023-01-01 at 14 08 53](https://user-images.githubusercontent.com/1227339/210171599-f6508d21-4618-459a-bd6c-e3f5b53ce98e.png)

### Very important notice:

***

> If there is an interaction model available, you will be able to import it directly. If it is not, choose en-US, aka English (US), during the creation of your skill and NOT your language. Later on, you can do the translation into your speech within the Alexa developer console.

***

# Creating the Skill

Navigate to https://developer.amazon.com/alexa/console/ask and login with the same credentials you use for your Alexa devices.

Click the button "Create Skill" in the upper right hand corner.

<img width="672" alt="Screenshot with create button" src="https://user-images.githubusercontent.com/1227339/210171446-df22b4b6-ef11-4120-a2c2-e524b928ad79.png">

## Name, Locale

Enter a skill name.

<img width="694" alt="Screenshot of name input" src="https://user-images.githubusercontent.com/1227339/210171533-188187b5-e090-4f36-b13a-46e62577ef66.png">

***

<img width="677" alt="Screenshot of German selection" src="https://user-images.githubusercontent.com/1227339/210171925-e11983dc-403f-4797-8b4a-882d1392677c.png">

The tutorial will proceed with German as an example for a language not English, not US.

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

## Importing the Code

1. Go to the latest release of the skill and download the zip file called [`AlexaActionsNoBinary.zip`](https://github.com/keatontaylor/alexa-actions/releases).
2. In the Alexa Developer Console open the Code editor of the skill.
3. Click `Import Code`.
4. Select the zip file you downloaded and click the root folder to select all files/folders.
_**Note**_ There currently is a single session import limit of 100 files in most deployments. You can deselect the three folders ending in `.dist-info/` as these are not needed for the skill to function and then only one import should be needed.
_**Alternatively**_ Select all except `isodate/` and then do a second import for just `isodate/`.

### Troubleshooting

* If you're skill doesn't work you might need to import with binaries so try again but with the zip file named [`AlexaActionsWithBinary.zip`](https://github.com/keatontaylor/alexa-actions/releases)

Don't get confused by a bunch of messages. There are just a lot of asynchronous tasks going on. Provisioning of the resources may take a little longer than one minute. If it doesn't seem to finish within two minutes, though, head back to https://developer.amazon.com/alexa/console/ask/ and find your new skill already listed.

<img width="892" alt="Screenshot of the skills list" src="https://user-images.githubusercontent.com/1227339/210173626-df0bc56d-2c93-47d3-a03c-471aa73a30a2.png">

# Configurations

In the moment of writing this the import does not work as flawlessly and some finishing is still required. Open your new skill if it is not open already.

## Configuring the Interaction Model

### Invocation Name

<img width="461" alt="Screenshot of skill invocation name in the checklist" src="https://user-images.githubusercontent.com/1227339/210235635-47deafdd-5538-4a04-9707-cf7c6be282f3.png">

Follow the menu to the "Skill Invocation Name". It has unfortunately been set to "change me" during the import. Set it to an invocation name of your choice. To help Alexa to detect it, it may be a good idea to use words of your language instead of our proposal "actionable notifications". 

It is not that important, because the skill is calling us, we don't call the skill by its name. Anyway you have to change it to make it testable. During testing it may be necessary to figure out, which name is working for you and you can come back here.

Before:

<img width="493" alt="before: change me" src="https://user-images.githubusercontent.com/1227339/210174006-9db6b268-ce34-4456-8314-a0be49f675b7.png">

After:

<img width="501" alt="after: actionable notifications" src="https://user-images.githubusercontent.com/1227339/210174035-64d4c5ec-fdf0-40ea-bc7d-5f3d34ca25da.png">

***

Click the "Save Model" button at the top.

***

### The JSON Editor

Head over to _**Build > CUSTOM > Interaction Model > JSON Editor**_. Check that your invocation name has been set. This is the file that holds all the code of your interaction model and you can edit it in this central place. All parts of the graphical user interface of the interaction model are writing to it.

<img width="578" alt="Screenshot of the JSON Editor" src="https://user-images.githubusercontent.com/1227339/210175334-f4cd412e-c537-4d97-83f8-d0adb00674df.png">

***

Click the "Build Model" button at the top.

***

### Checking Success

After a little while building of the model has been finished. We now can test, that it is addressable. _**Open Test > Development**_. Within the _Alexa Simulator_ use your language to open the skill with it's invocation name. In English you would type "open actionable nofications" if the given name is "actionable notifications".

<img width="543" alt="Screenshot of skill invocation within the Alexa Simulator" src="https://user-images.githubusercontent.com/1227339/210175049-4b9d75ec-a018-4052-8cc9-b30037559744.png">

It should complain about the answer of the skill. That proves that the skill is addressable. It still does not work, because the code has not been configured yet. If it doesn't relate to the skill at all, it is not addressable and you have to check your setup.

## Configuring the Python Code

It's time to connect the skill to Home Assistant. Open "Code > Skill Code > lambda > lambda_function.py".

<img width="811" alt="Screenshot of the lambda function file" src="https://github.com/keatontaylor/alexa-actions/assets/49846893/32c1347e-7edf-4ed3-bcb3-b888c9066d64">

Insert the outside URL to your Home Assistant installation into the variable `HOME_ASSISTANT_URL`. Replace the example URL.

In case you don't possess a valid certificate, you may want to set `VERIFY_SSL` to `False`. If you use the "Duckdns addon" with "Let's Encrypt", your certificate should be valid, though.

Create a long lived token within Home Assistant and insert it into the `TOKEN` variable. 

Let the token variable empty, if you want to use account linking. Find account the account linking setup under _**Build > TOOLS > Account linking**_.

***

Click the button "Deploy" in the upper right hand corner.

***

### Checking Success

After a little while deployment of the model has been finished. We now test, that it can speak to our Home Assistant system. _**Open Test > Development**_. Within the _Alexa Simulator_ use your lange to open the skill with it's invocation name. In English you would type "open actionable notification" if the given name is "actionable notifications".

<img width="432" alt="Screenshot of a successful connection to HA" src="https://user-images.githubusercontent.com/1227339/210187728-4447abb0-7c19-452f-9514-8123c6f12b79.png">

We now should get a response speaking the content of `input_text.alexa_actionable_notification`, that we did setup. The Skill did successfully connect to the Home Assistant system. If it didn't you have to check your setup.

***

Head to the next step: [Home Assistant Talking to Alexa (The Script)](./Home-Assistant-Talking-to-Alexa-(The-Script))

***