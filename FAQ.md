# Frequently Asked Questions
A list of common questions and answers. This is intended to ensure that the installation guide does not grow exponentially and instead serves as a common place to answer common questions.

### Skill Linking Fails
This might mean that for whatever reason that Amazon's authentication servers cannot communicate with your Home Assistant installation to setup the account linking. Verify your `Account Linking` configuration, or switch to use `long lived tokens` as described in [Alexa Talking to Home Assistant (The Skill)](./Alexa-Talking-to-Home-Assistant-(The-Skill))

### Alexa cannot find your skill

* Make sure the language of the skill matches the language settings of your targeted device. (Language settings can be done in the Alexa App for each Echo device.)

![Screenshot 2022-12-31 at 14 31 17](https://user-images.githubusercontent.com/1227339/210138622-82c0e89d-041b-4bea-80cd-50a1adf03080.png)

* Ensure that the invocation name under intents has been changed from `change me` to anything you want to use. 

![Screenshot 2022-12-31 at 14 31 45](https://user-images.githubusercontent.com/1227339/210138569-6b1569d1-f959-4083-99c9-dd5a9899f7e8.png)

* Build and deploy both *interaction model* and *code*.

![Screenshot 2022-12-31 at 14 31 58](https://user-images.githubusercontent.com/1227339/210138562-9dee94de-b781-45b4-b267-f912ee32e678.png)

![Screenshot 2022-12-31 at 14 32 18](https://user-images.githubusercontent.com/1227339/210138553-53bba69c-2388-4caf-8440-9724454c7bff.png)

* When testing in the developer console use the language and the invocation name you did choose.

![Screenshot 2022-12-31 at 14 32 56](https://user-images.githubusercontent.com/1227339/210138517-07c3c308-05c9-4f17-89d2-b2ea282a8649.png)

* Open your Alexa App and check that the skill has been installed.

## Which version of Python is the skill running?

At the moment of checking the docs: [3.7](https://developer.amazon.com/en-US/docs/alexa/hosted-skills/build-a-skill-end-to-end-using-an-alexa-hosted-skill.html#considerations)

<img width="553" alt="Screenshot 2023-01-08 at 10 44 04" src="https://user-images.githubusercontent.com/1227339/211189573-a33db0b4-f733-43a4-9916-f4f53ef64bf4.png">


