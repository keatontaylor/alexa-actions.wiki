# Goals

This step summarizes the requirements for using Alexa Actionable Notifications. The goal is to give you the best orientation and save you a lot of time. You don't walk alone.

# Prerequisites

## Amazon Account

Your echo devices are connected to your Amazon account. You can login to the [developer console for Alexa skills](https://developer.amazon.com/alexa/console/ask). 

<img width="600" alt="Screenshot of ask account" src="https://user-images.githubusercontent.com/1227339/210148588-01492491-99a0-4cf2-872a-a3bfa9c826a9.png">

[You don't need to register for an AWS developer account](https://developer.amazon.com/en-US/docs/alexa/hosted-skills/alexa-hosted-skills-personal-aws.html), as long as your skill doesn't exceed [the limits of typical personal usage of AWS resources.](https://developer.amazon.com/en-US/docs/alexa/hosted-skills/usage-limits.html).

<img width="600" alt="" src="https://user-images.githubusercontent.com/1227339/210223812-7ea406ca-d682-4cf4-8771-dea734ece357.png">

Note: You can't install into your account and speak to a device connected to your wife's account or vice versa. Even within the same room, the skill and devices have to belong to the same account. (And they still call these dumb devices smart.)

## Alexa Media Player

Alexa Actionable Notifications make use of the [Alexa Media Player](https://github.com/custom-components/alexa_media_player) custom component. Install it via [HACS](https://hacs.xyz). Make sure it is up and running. Get acquainted to the usage before going on.

<img width="600" alt="Screenshot of Alexa Media Player inside HACS" src="https://user-images.githubusercontent.com/1227339/210148689-e7ac79d0-7770-4727-a559-6a63918a0054.png">

## Accessibility from outside

The Alexa skill needs access to your Home Assistant. There are different approaches to this, including the services of Nabucasa, Cloudflare, Duckdns, and Let’s Encrypt. Please use search machines to figure out your unique solution.

If you choose the [Duckdns addon](https://github.com/home-assistant/addons/tree/master/duckdns), consider the [NGINX proxy addon](https://github.com/home-assistant/addons/tree/master/nginx_proxy) to separate external HTTPS from internal HTTP.

<img height="300" alt="Screenshot of Duckdns addon" src="https://user-images.githubusercontent.com/1227339/210167552-261d8771-05ec-4f1b-8457-fa1cbf57d32f.png">

<img height="300" alt="Screenshot of NGINX add" src="https://user-images.githubusercontent.com/1227339/210167551-a218e7cf-260f-4939-a4c5-127bf68343c9.png">

## Find your *locale code*

The following languages are [currently supported](https://developer.amazon.com/en-US/docs/alexa/custom-skills/develop-skills-in-multiple-languages.html) by the Alexa developer console. In doubt, open the Alexa App and check out the language settings of your target echo device.

![Screenshot 2022-12-31 at 16 27 14](https://user-images.githubusercontent.com/1227339/210145247-4f173cdd-c4d0-4e9a-9381-d95a91446605.png)

## Know the reload features of the _Developer Tools_ 

YAML configurations have to be reloaded multiple times. They can be reloaded selectively without requiring a restart. 

<img width="600" alt="Screenshot of the developer tools" src="https://user-images.githubusercontent.com/1227339/210170096-c6597e28-f0e3-4337-b7d7-17a962b8716f.png">

You find the _**Developer Tools**_ within the main menu of Home Assistant. Select the _**YAML**_ tab.


***

Head to the next step: [Initial Configration](./Initial-Home-Assistant-Configuration)

***