**wrktoolbox** supports built-in plugins. Currently a single built-in plugins is implemented.

| Built-in plugin | Description |
|--|--|
| wrktoolbox.plugins.clientip | Obtains the public IP address of the agent where benchmark suites are running. |

# Client IP
Obtains the public IP address of the agent where benchmark suites are running. This is achieved by making a GET HTTP request to an endpoint, that returns the client IP address inside the response body. By default, [`https://api.ipify.org`](https://api.ipify.org) is used, but this can be configured in the following two ways:

* configuring an environmental variable `WRKTOOLBOX_CLIENT_IP_SOURCE_URL`
* configuring a suite metadata value `client_ip_source_url`

In both cases, the URL must be configured to an endpoint that returns the client IP address inside the response text (ideally, only the client IP address). If a web request fails, three attempts are repeated, with a delay of 0.5 seconds between each retry.

YAML
```yaml
plugins:
  - wrktoolbox.plugins.clientip
```