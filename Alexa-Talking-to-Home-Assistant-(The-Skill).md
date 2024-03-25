# Goals

* Import the skill
* Configure the skill
* Check the connection

You will use an automatic import directly from GitHub. Screenshots show it step by step.

# Prerequisites

You did follow along the [previous steps](./Initial-Home-Assistant-Configuration).

* Your Amazon developer Account is set up
* The HACS Alexa Media Player integration is up and running
* Your Home Assistant system is accessible from outside and you know the URL
* You decided for a language aka the local code of Alexa
* You created and loaded `input_text.alexa_actionable_notification`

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

The tutorial will proceed with German as an example for a language rather than English.

***

Click the button "Next" in the upper right hand corner.

## Experience, Model, Hosting service

In the following selections choose "Other" > "Custom" > "Alexa-hosted (Python)".

<img width="345" alt="Screenshot of Python skill selection" src="https://user-images.githubusercontent.com/1227339/210172237-899429f0-cbb1-4792-a4b6-f97207386e06.png">

***

Select your "Hosting region".

<img width="488" alt="Screenshot of region selection" src="https://user-images.githubusercontent.com/1227339/210172313-d4e60887-b62c-4b1f-a5d1-4ceb533f4b95.png">

Click the button "Next" in the upper right hand corner.

***

Import the custom skill from https://github.com/keatontaylor/alexa-actions.git

<img width="588" alt="Screenshot of import skill" src="https://github.com/keatontaylor/alexa-actions/assets/49846893/a113fa56-7eab-48e5-ad4b-29de1244e3ce">

At this point the skill will be created and should finish in a minute or two and the _**Build > Custom**_ screen will be shown.

# Configuration

## Configuring the Interaction Model

### Invocation Name

<img width="461" alt="Screenshot of skill invocation name in the checklist" src="https://user-images.githubusercontent.com/1227339/210235635-47deafdd-5538-4a04-9707-cf7c6be282f3.png">

In the menu, choose _**Invocations > Skill Invocation Name**_. The **Skill Invocation Name** defaults to "change me" during the import. Set it to an invocation name of your choice. To help Alexa detect what you speak, it may be a good idea to use words of your language instead of our proposed "actionable notifications". 

It is not that important, because the skill is calling us, we don't call the skill by its name. Anyway you _**have**_ to change it to make it testable and it _**has**_ to be unique to your Alexa's installed skills. During testing it may be necessary to figure out which name is working for you and you can come back here and edit, save & build.

Before:

<img width="493" alt="before: change me" src="https://user-images.githubusercontent.com/1227339/210174006-9db6b268-ce34-4456-8314-a0be49f675b7.png">

After:

<img width="501" alt="after: actionable notifications" src="https://user-images.githubusercontent.com/1227339/210174035-64d4c5ec-fdf0-40ea-bc7d-5f3d34ca25da.png">

### Interaction Model

Expand the Interaction Model menu item

## Intents

Verify that _**> Intents**_ shows (11).  If not then the import custom skill from a previous step was missed or failed.  You can overwrite the intents in the JSON Editor by copying and pasting the contents of your language file from the [skill-package/interactionModels/custom/](https://github.com/keatontaylor/alexa-actions/tree/master/skill-package/interactionModels/custom) folder.

## JSON Editor

 > _**JSON Editor**_. Double-check that your invocation name has been set. This is the file that holds all the code of your language specific interaction model and you can edit it in this central place. All parts of the graphical user interface of the interaction model are writing to it.

<img width="578" alt="Screenshot of the JSON Editor" src="https://user-images.githubusercontent.com/1227339/210175334-f4cd412e-c537-4d97-83f8-d0adb00674df.png">

Click the "Save Model" button at the top.

***

Click the "Build Skill" button at the top

### Checking Success

After a short while, building of the model will finish. We now can test that it is addressable.

***

_**Open Test > Development**_ and change `Test is disabled for this skill.` from `Off` to `Development`. Within the _Alexa Simulator_ use your language to open the skill with it's invocation name. In English you would type "open actionable notifications" if the given name is "actionable notifications".

<img width="543" alt="Screenshot of skill invocation within the Alexa Simulator" src="https://user-images.githubusercontent.com/1227339/210175049-4b9d75ec-a018-4052-8cc9-b30037559744.png">

It should complain about the answer of the skill. That proves that the skill is addressable. It still does not work, because the code has not been configured yet. If it doesn't relate to the skill at all, it is not addressable and you have to check your setup.

## Configuring the Python Code

Open "Code > Skill Code > lambda > lambda_function.py".

<img width="811" alt="Screenshot of the lambda function file" src="https://github.com/keatontaylor/alexa-actions/assets/49846893/32c1347e-7edf-4ed3-bcb3-b888c9066d64">

Edit the variable `HOME_ASSISTANT_URL` and replace the example URL with the _external_ URL to your Home Assistant installation. 

In case you don't possess a valid certificate, you may want to set `VERIFY_SSL` to `False`. If you use the "Duck DNS" addon with "Let's Encrypt" your certificate should be valid though.

Optionally, create a long lived token within Home Assistant and insert it into the `TOKEN` variable.  If empty, you will have to use account linking which you can find under _**Build > TOOLS > Account linking**_.

***

## Importing additional required functions

1. Go to the latest release of the skill and download the zip file called [`AlexaActionsNoBinary.zip`](https://github.com/keatontaylor/alexa-actions/releases)
2. In the Alexa Developer Console switch to the Code editor of the skill
3. Click `Import Code`
4. Select the zip file you downloaded and select the following files and folders:
* typing_extensions.py
* &#95;&#95;pycache&#95;&#95;/
* isodate/
* pydantic/

You should then see the following:

<img width="811" alt="Screenshot of the Skill Code lambda folder" src="https://github.com/keatontaylor/alexa-actions/assets/49846893/7cfad707-e5b9-454e-a3f2-f75d0df87062)</img>

### Troubleshooting
* If you're skill doesn't work you might need to import with binaries so try again but with the zip file named [`AlexaActionsWithBinary.zip`](https://github.com/keatontaylor/alexa-actions/releases).  Note: There is a 100 file import limit and you might need to break up the import into multiple smaller selections.

* Don't get confused by a bunch of messages! There are just a lot of asynchronous tasks going on. Provisioning of the resources may take a little longer than one minute. If it doesn't seem to finish within two minutes, though, head back to https://developer.amazon.com/alexa/console/ask/ and see if your new skill is already listed.

<img width="892" alt="Screenshot of the skills list" src="https://user-images.githubusercontent.com/1227339/210173626-df0bc56d-2c93-47d3-a03c-471aa73a30a2.png">

***

Click the "Deploy" button in the upper right hand corner.

***

### Checking Success

When the deployment of the model has finished, we can now test that it can speak to our Home Assistant system. _**Open Test > Development**_. Within the _Alexa Simulator_ use your language to open the skill with it's invocation name. In English you would type "open actionable notifications" (if the given name is "actionable notifications")

<img width="432" alt="Screenshot of a successful connection to HA" src="https://user-images.githubusercontent.com/1227339/210187728-4447abb0-7c19-452f-9514-8123c6f12b79.png">

We should now get a response speaking the content of `input_text.alexa_actionable_notifications`, that we setup earlier in Home Assistant. If all is working correctly, the Skill will connect to your Home Assistant system and will speak the content of your `input_text. If it didn't you have start from the beginning and check everything thoughly! Or delete the Skill and try again!!

***

Head to the next step: [Home Assistant Talking to Alexa (The Script)](./Home-Assistant-Talking-to-Alexa-(The-Script))

***