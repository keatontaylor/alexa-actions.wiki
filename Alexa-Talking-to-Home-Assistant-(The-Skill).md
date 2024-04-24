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

Check if there [interaction model](https://github.com/keatontaylor/alexa-actions/tree/master/skill-package/interactionModels/custom) for your language.

As of `2024-04-24` the following languages are supported:
* German (de-DE.json)
* British English (en-GB.json)
* American English (en-US.json)
* Spanish (es-ES.json)
* French (fr-FR.json)
* Italian (it-IT.json)
* Brazilian Portuguese (pt-BR.json)

### Very important notice:

***

> If there is an interaction model available, you will be able to import it directly. If it is not, choose en-US, aka English (US), during the creation of your skill and NOT your language. Later on, you can do the translation into your speech within the Alexa developer console.

***

# Creating the Skill

Navigate to https://developer.amazon.com/alexa/console/ask and login with the **same credentials you use for your Alexa devices**.

Click the button "Create Skill" in the upper right hand corner.

<img width="600" alt="Screenshot with create button" src="https://user-images.githubusercontent.com/1227339/210171446-df22b4b6-ef11-4120-a2c2-e524b928ad79.png">

### Skill Name

<img width="600" alt="Screenshot of name input" src="https://user-images.githubusercontent.com/1227339/210171533-188187b5-e090-4f36-b13a-46e62577ef66.png">

### Skill Locale

<img width="600" alt="Screenshot of German selection" src="https://user-images.githubusercontent.com/1227339/210171925-e11983dc-403f-4797-8b4a-882d1392677c.png">

Click the button "Next" in the upper right hand corner.

### Skill Hosting Service
In the following selections choose `Other" > "Custom" > "Alexa-hosted (Python)`.

<img width="600" alt="Screenshot of Python skill selection" src="https://user-images.githubusercontent.com/1227339/210172237-899429f0-cbb1-4792-a4b6-f97207386e06.png">

## Skill Hosting Region

<img width="600" alt="Screenshot of region selection" src="https://user-images.githubusercontent.com/1227339/210172313-d4e60887-b62c-4b1f-a5d1-4ceb533f4b95.png">

Click the button "Next" in the upper right hand corner.

### Finishing Setup
**Note:** Importing the skill no longer works due to the requirement for external libraries.

From the following options choose `Start from Scratch`

<img width="600" alt="Screenshot of import skill" src="https://github.com/keatontaylor/alexa-actions/assets/49846893/a113fa56-7eab-48e5-ad4b-29de1244e3ce">

At this point the skill will be created and should finish in a minute or two and the _**Build > Custom**_ screen will be shown.

# Configuration

### Invocation Name

<img width="600" alt="Screenshot of skill invocation name in the checklist" src="https://user-images.githubusercontent.com/1227339/210235635-47deafdd-5538-4a04-9707-cf7c6be282f3.png">

In the menu, choose _**Invocations > Skill Invocation Name**_. The **Skill Invocation Name** defaults to "change me" during the import. Set it to an invocation name of your choice. To help Alexa detect what you speak, it may be a good idea to use words of your language instead of our proposed "actionable notifications". 

It is not that important, because the skill is calling us, we don't call the skill by its name. Anyway you _**have**_ to change it to make it testable and it _**has**_ to be unique to your Alexa's installed skills. During testing it may be necessary to figure out which name is working for you and you can come back here and edit, save & build.

Before:

<img width="600" alt="before: change me" src="https://user-images.githubusercontent.com/1227339/210174006-9db6b268-ce34-4456-8314-a0be49f675b7.png">

After:

<img width="600" alt="after: actionable notifications" src="https://user-images.githubusercontent.com/1227339/210174035-64d4c5ec-fdf0-40ea-bc7d-5f3d34ca25da.png">

## Interaction Model

Expand the `Interaction Model` menu item

### JSON Editor
In the repository go to [Interaction Models Folder](https://github.com/keatontaylor/alexa-actions/tree/master/skill-package/interactionModels/custom) and open the json file containing your interaction model and past it to the editor. Make sure the language you selected in the editor matches the one your importing from the repository.

 > _**JSON Editor**_. Double-check that your invocation name has been set. This is the file that holds all the code of your language specific interaction model and you can edit it in this central place. All parts of the graphical user interface of the interaction model are writing to it.

<img width="600" alt="Screenshot of the JSON Editor" src="https://github.com/keatontaylor/alexa-actions/assets/45077772/49a32086-2cba-4acc-ba6a-1e547b67fd28">

Click the "Save Model" button at the top

Click the "Build Skill" button at the top

### Checking Success

After a short while, building of the model will finish. We now can test that it is addressable.

***

_**Open Test > Development**_ and change `Test is disabled for this skill.` from `Off` to `Development`. Within the _Alexa Simulator_ use your language to open the skill with it's invocation name. In English you would type "open actionable notifications" if the given name is "actionable notifications".

<img width="600" alt="Screenshot of skill invocation within the Alexa Simulator" src="https://user-images.githubusercontent.com/1227339/210175049-4b9d75ec-a018-4052-8cc9-b30037559744.png">

It should complain about the answer of the skill. That proves that the skill is addressable. It still does not work, because the code has not been configured yet. If it doesn't relate to the skill at all, it is not addressable and you have to check your setup.

## Importing the Python Code
Open the [latest release](https://github.com/keatontaylor/alexa-actions/releases) of the skill and download the zip file `AlexaActionsNoBinaryLinux.zip`.

Go to the code editor of your skill and click `Import Code`. 

<img width="600" alt="Import code Popup" src="https://github.com/keatontaylor/alexa-actions/assets/45077772/b6081ffd-fc61-46c1-95a3-ee8614bf407f">

Select the zip file you downloaded and it should display something like this

<img width="600" alt="Import code Popup" src="https://github.com/keatontaylor/alexa-actions/assets/45077772/45f58b9d-dac0-49cf-a998-94926a434511">

Now select the folder named `lambda`. Optionally you can unselect any folder that has `dist` in it as those are not required and doing so will possibly prevent you from having to do this process twice.

If Alexa complains that there are too many files, you might have to do this in 2 steps where you select half of the folders from within lambda and then do the same for the rest.

After you finish importing everything you should be able to see the code in the editor and it should look something like this

<img width="600" alt="Screenshot of the lambda function file" src="https://github.com/keatontaylor/alexa-actions/assets/49846893/32c1347e-7edf-4ed3-bcb3-b888c9066d64">

If it looks like everything is imported than you can move to the next step.

## Configuring the Python Code

Open `Code > Skill Code > lambda > lambda_function.py`.

<img width="600" alt="Screenshot of the lambda function file" src="https://github.com/keatontaylor/alexa-actions/assets/49846893/32c1347e-7edf-4ed3-bcb3-b888c9066d64">

Edit the variable `HOME_ASSISTANT_URL` and replace the example URL with the _external_ URL to your Home Assistant installation. 

In case you don't possess a valid certificate, you may want to set `VERIFY_SSL` to `False`. If you use the "Duck DNS" addon with "Let's Encrypt" your certificate should be valid though.

Optionally, create a long lived token within Home Assistant and insert it into the `TOKEN` variable.  If empty, you will have to use account linking which you can find under _**Build > TOOLS > Account linking**_.

Click the "Deploy" button in the upper right hand corner.

### Checking Success

When the deployment of the model has finished, we can now test that it can speak to our Home Assistant system. _**Open Test > Development**_. Within the _Alexa Simulator_ use your language to open the skill with it's invocation name. In English you would type "open actionable notifications" (if the given name is "actionable notifications")

<img width="600" alt="Screenshot of a successful connection to HA" src="https://user-images.githubusercontent.com/1227339/210187728-4447abb0-7c19-452f-9514-8123c6f12b79.png">

We should now get a response speaking the content of `input_text.alexa_actionable_notifications`, that we setup earlier in Home Assistant. If all is working correctly, the Skill will connect to your Home Assistant system and will speak the content of your `input_text. If it didn't you have start from the beginning and check everything thoughly! Or delete the Skill and try again!!

### Troubleshooting
* If you're skill doesn't work you might need to import with binaries so try again but with the zip file named [`AlexaActionsWithBinary.zip`](https://github.com/keatontaylor/alexa-actions/releases).  Note: There is a 100 file import limit and you might need to break up the import into multiple smaller selections by repeating the import process multiple times.

* Don't get confused by a bunch of messages! There are just a lot of asynchronous tasks going on. Provisioning of the resources may take a little longer than one minute. If it doesn't seem to finish within two minutes, though, head back to https://developer.amazon.com/alexa/console/ask/ and see if your new skill is already listed.

<img width="600" alt="Screenshot of the skills list" src="https://user-images.githubusercontent.com/1227339/210173626-df0bc56d-2c93-47d3-a03c-471aa73a30a2.png">

***

Head to the next step: [Home Assistant Talking to Alexa (The Script)](./Home-Assistant-Talking-to-Alexa-(The-Script))

***