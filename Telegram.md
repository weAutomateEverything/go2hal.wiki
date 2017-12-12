# Proxy Support

proxy support is managed via the standard OS environment variables
* HTTP_PROXY=http://(user):(password)@(proxy server):(port)
* HTTPS_PROXY=http://(user):(password)@(server):(port)

All HTTP traffic will then be routed via the proxy above. If you want to exclude certain hosts, you would need to add an environment variable, so if you wanted google and stachexchange to bypass the proxy, you would
* NO_PROXY=google.com,stackexchange.com 