Please, feel free to add new entries, if you can include the answer. Questions without answers in [Signal K Slack](https://app.slack.com/client/T02ENM6QA/C02ENM6QJ) ([join](http://slack-invite.signalk.org/)) or as Github Issues.

#### How to disable security? OR I have lost my admin password, what do I do?

Remove this section from your settings.json (that is usually located at $HOME/.signalk/settings.json)
```
  "security": {
    "strategy": "./tokensecurity"
  },
```

If your server is started with `--securityenabled` argument you need to remove that to disable security.

#### WebSocket connections are being dropped and syslog shows "Send buffer overflow, terminating connection"

Some WebSocket client connects with a url that causes the server to send it data continuously, but the client never reads the data. The outgoing buffer on the server grows and eventually the server cuts the connection to safeguard its wellbeing. The client should connect with `subscribe=none` query parameter, if it does not care for the data stream.


