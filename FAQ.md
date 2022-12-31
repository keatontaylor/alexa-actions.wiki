# Frequently Asked Questions
A list of common questions and answers. This is intended to ensure that the installation guide does not grow exponentially and instead serves as a common place to answer common questions.

### Skill Linking Fails

This might mean that for whatever reason that Amazon's authentication servers cannot communicate with your Home Assistant installation to setup the account linking. Verify your `Account Linking` configuration, or switch to use `long lived tokens` as described in [Alexa Talking to Home Assistant (The Skill)](./Alexa-Talking-to-Home-Assistant-(The-Skill))

### Alexa cannot find your skill

Ensure that you have installed the [Alexa Media Player](https://github.com/custom-components/alexa_media_player) custom component via [HACS](https://hacs.xyz) and check it is configured as expected.

Ensure that the Skill ID has been setup up as described in [Home Assistant Talking to Alexa (The Script)](./Home-Assistant-Talking-to-Alexa-(The-Script)).