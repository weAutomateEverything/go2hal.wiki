# Adding a BOT
*  Using telegram, use the [Botfather](https://core.telegram.org/bots) to create a new bot token. 
*  Using a rest client, call HAL via

<b></b>

    POST http://localhost:8000/bot - you can replace localhost with your domain name
    BODY: { "Token":"<Your bot token here>"}`

You should get back a response code 200.

# Groups
The Bot currently has 3 types of groups, each with their own funciton

## HeartBeat
The group is for those that administer the bot and is the most noisy group. You can think of this group as the debug group, where alot of technical information will be sent, for example
* A heartbeat every hour so you know the bot is still alive
* Any exceptions or crashes
* All errors that might not be send to the technical group as it hasn't breached a threshold

To tell HAL which group is the alert group 
1. Add the bot to the group 
1. Execute /SetHeartbeatGroup in the group
1. the bot should respond to state its set the group as the heartbeat group

## Technical
The group is being for developers, who want to know what is happening with their applications. Information sent to this group might be too technical for your average user. 

To tell HAL which group is the technical group
1. Add HAL to the group
2. Execute /SetGroup inside the group 
3. HAL should respond to say the group has been set 

## Non Technical 
Messages sent to this group are meant for a wider non technical audience. Alerts will be in more plain simple 
english. 

To tell HAL which group is the non technical group.
1. Add HAL to the group
2. execute /SetNonTechGroup from the group 
3. HAL should respond that the non technical group has been set. 

# Proxy Support

proxy support is managed via the standard OS environment variables
* HTTP_PROXY=http://(user):(password)@(proxy server):(port)
* HTTPS_PROXY=http://(user):(password)@(server):(port)

All HTTP traffic will then be routed via the proxy above. If you want to exclude certain hosts, you would need to add an environment variable, so if you wanted google and stachexchange to bypass the proxy, you would
* NO_PROXY=google.com,stackexchange.com 

# Commands
[SetHeartbeatGroup](https://github.com/zamedic/go2hal/wiki/Telegram#heartbeat)

[SetGroup](https://github.com/zamedic/go2hal/wiki/Telegram#technical)

[SetNonTechGroup](https://github.com/zamedic/go2hal/wiki/Telegram#non-technical)

[RebuildChefNode](https://github.com/zamedic/go2hal/wiki/Chef-Service#rebuildchefnode)