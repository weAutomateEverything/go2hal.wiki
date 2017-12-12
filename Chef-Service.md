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