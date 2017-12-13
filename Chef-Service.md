HAL can integrate with [Chef](https://www.chef.io/) to automatically discover nodes to monitor and perform actions on. 

# Configure
## Adding Chef
To add a chef endpoint, call the following rest service

    POST http://<address>:8000/config/chef
    BODY
    {
      "Name":"<Name>",
      "Key":"<Key>",
      "URL:"<URL>"
    }

* Name - User ID on the chef server
* Key - private key for the user (replace line breaks with \n)
* URL - is the chef server URL used to connect too. Is using orgs you should include your org in the url

## Adding Recipes

HAL uses recipes to search for nodes. So, for example, you have a recipe called "website-recipe" that you use to to deploy your website to a node. Within HAL, you can add this recipe, with a user friendly name, for example "Public Website", so when your users interact with the bot, they simply have to select the user friendly name. 

To add a recipe, execute the following Rest request 

    POST http://<address>:8000/config/chef/recipe
    BODY 
    {
      "FriendlyName": "<Friendly Name>",
      "RecipeName": "<Recipe Name>"
    }

## Adding Environments
You may wish to have your bot only interact with certain environments, for example you may want the bot to only be able to see your Non production environment. In this case, you would add Acceptance* and Union* to the environment config. 

To add an environment, execute the following Rest request
    
    POST http://<address>:8000/config/chef/environment
    BODY
    {
      "EnvironmentName":"<Chef environment name>",
      "FriendlyName": "<User friendly name>"
    }

# Telegram Commands

## RebuildChefNode
The rebuild chef node will only be available to users if the chef server has been configured as per [adding-chef](https://github.com/zamedic/go2hal/wiki/Chef-Service#adding-chef)

When the user selects the command they will be presented with the following sequence
1. A list of recipes, displayed by their friendly names, as per [adding recipes](https://github.com/zamedic/go2hal/wiki/Chef-Service#adding-recipes)
1. A list of environments, displayed by their friend names as per [adding environments](https://github.com/zamedic/go2hal/wiki/Chef-Service#adding-environments)
1. A list of nodes that match recipe and environment selected

Once the user selects a node, the node will then be rebuilt. 
