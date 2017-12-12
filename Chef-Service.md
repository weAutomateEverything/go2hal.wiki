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