The callout service allows you to invoke a callout to your support service. This is done in 2 ways

1. SNMP Message
1. [JIRA Ticket](https://github.com/zamedic/go2hal/wiki/JIRA)

Internally, callout will be invoked once a health check fails and passes a thresh hold. 

If any of the above methods are not setup, they will be ignored. 

You can also invoke callout by calling the following restful endpoint 

    POST http://<address>:8000/callout
    BODY
    {
      "Title":"foobar",
      "Description":"Its broken"
    }

