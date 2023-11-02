[ChiaDog](https://github.com/martomi/chiadog) provides farm monitoring and alerts. ChiaDog allows users to setup and configure advanced alerting on a large variety of platforms such as Discord, Telegram, Slack, and more, through the use of Webhooks and other APIs. Machinaris uses a [fork of Chiadog](https://github.com/guydavis/chiadog) with enhancements.

NOTICE: As of mid-2023 with the release of Chia 2.0 requiring binary deployment for GPU-support of farming, the workaround for Chiadog alerting when your farm successfully wins a block, [no longer works](https://github.com/Chia-Network/chia-blockchain/issues/11955).  So don't expect an Alert, however the block win will appear on the main Machinaris page (look for Mario...) the following day.  

![Example](https://github.com/guydavis/machinaris-unraid/blob/master/docs/img/ChiaDog-1-Example.png?raw=true)

As shown above, notifications are also shown in the Machinaris WebUI, on the Alerts page.

# Configuration

To configure ChiaDog within Machinaris, please select the "Alerts" tab under the "Settings" button on the left side panel.

![Alert Config](https://github.com/guydavis/machinaris-unraid/blob/master/docs/img/ChiaDog-2-Config.png?raw=true)

Enabled by default for each full-node and harvester, you may choose to disable Chiadog by editing the line `enable` line and clicking Save:

```
...
chia_logs:
  file_log_consumer:
    enable: false
...
```

You can then Remove All from the Alerts page.  It may take a while for all past Alerts to stay purged.  Please be patient!

Each integration is described below.  For more details, see the [Chiadog](https://github.com/martomi/chiadog/blob/main/INTEGRATIONS.md) project.

## Pushover

Pushover is a service that allows you to have Push Notifications sent directly to your phone, to learn more, see their website 
[here.](https://pushover.net)

**Please Note, Pushover is a Paid Subscription**

To get Pushover to work with ChiaDog, simply get your API Token & Key, and add them to the config, and set Enable to True;

```
  pushover:
    enable: true
    daily_stats: true
    wallet_events: true
    credentials:
      api_token: 'Your_API_Token'
      user_key: 'Your_API_Key'
```
_Don't delete the ' marks_

## Telegram

To use Telegram notifications, you will need to create a Telegram Bot, please see Telegram's documentation on this 
[here.](https://core.telegram.org/bots)

You will also need the Chat ID of the chat in which you would like your Telegram Bot to post Alerts, get the Chat ID by following instructions 
[here.](https://sean-bradley.medium.com/get-telegram-chat-id-80b575520659)

Finally, set Enable to True, and insert your Bot's API Token and the Chat ID;

```
  telegram:
    enable: true
    daily_stats: true
    wallet_events: true
    credentials:
      bot_token: 'Your_API_Token'
      chat_id: 'Your_Chat_ID'
```
_Don't delete the ' marks_

## E-mail (SMTP)

ChiaDog is able to send Email Alerts, but this will require an Email Account and information about your Email's SMTP Server.

Below is a table of the most commonly used email services, their documentation on their SMTP Servers, and their general info.

| Service Documentation | SMTP Server | Supported Ports | Encryption |
| :---: | ------------- | ------------- | ------------- |
| [Google Gmail](https://support.google.com/a/answer/176600?hl=en) | `smtp-relay.gmail.com` | 25, 465, or 587 | SSL/TLS |
| [Outlook Mail](https://support.microsoft.com/en-us/office/pop-imap-and-smtp-settings-for-outlook-com-d088b986-291d-42b8-9564-9c414e2aa040) | `smtp-mail.outlook.com` | 993 | STARTTLS |
| [iCloud Mail](https://support.apple.com/en-us/HT202304) | `imap.mail.me.com` | 587 | SSL/TLS |

1. Set Enable to True
2. Set Sender Address and Name.  
_This can be anything._
3. Set Recipient Address.  
_This can be any valid address you wish to use._
4. Enter your account's username and password  
_If you have **Two Factor Authentication** On, please see your service's documentation before proceeding._
5. Set **Host** to your service's SMTP Server
6. Set **Port** to your service's SMTP Port

```
  smtp:
    enable: true
    daily_stats: true
    wallet_events: true
    credentials:
      sender: 'chia@example.com'
      sender_name: 'chiadog'
      recipient: 'you@example.com'
      username_smtp: 'username'
      password_smtp: 'password'
      host: 'smtp.example.com'
      port: 587
```
_Don't delete the ' marks_

## Discord

Integrating ChiaDog to your Discord Server is extremely easy, all you need is a Webhook URL. See instructions [here.](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks)

Set Enable to True, and enter your Webhook URL.

```
  discord:
    enable: true
    daily_stats: true
    wallet_events: true
    credentials:
      webhook_url: 'https://discord.com/api/webhooks/...'
```
_Don't delete the ' marks_

## Slack

Similarly to Discord, Slack only requires a Webhook URL to function, however it's a few more steps to get this setup. See Slack's documentation [here.](https://api.slack.com/messaging/webhooks)

Set Enable to True, and enter your Webhook URL.

```
  slack:
    enable: true
    daily_stats: true
    wallet_events: true
    credentials:
     webhook_url: 'https://hooks.slack.com/services/...'
```
_Don't delete the ' marks_

## MQTT

ChiaDog is able to communicate with MQTT / Internet of Things Integrations, it specifically uses Paho-Mqtt, with documentation found [here.](https://pypi.org/project/paho-mqtt/)

```
  mqtt:
    enable: false
    daily_stats: true
    wallet_events: true
    topic: chia/chiadog/alert
    qos: 1
    retain: false
    credentials:
      host: '192.168.0.10'
      port: 8883
      username: ''
      password: ''
```
_Don't delete the ' marks_

## Ignore Alerts

Getting too many alerts from Chiadog? This enhanced version offers a setting to either an **allow** (to selectively include)  or **ignore** (to selectively exclude). This `allow` or `ignore` are optionally applied to a particular notifier, as set in the Chiadog config file, available from the Settings | Alerts page of the Machinaris WebUI, for each [[Workers|worker]]. 

For example, to only skip LOW priority alerts spamming Discord, you could edit the Settings | Alert page for a specific worker & blockchain as follows:

```
  discord:
    enable: false
    daily_stats: true
    wallet_events: true
    credentials:
      webhook_url: 'https://discord.com/api/webhooks/...'
    ignore:
      priority: 'low'
``` 

The standard ignore clause should have one of `priority` (low, normal, high), `service` (full_node, harvester, farmer, daily, wallet), `type` (user, daily_stats, plotincrease, plotdecrease), or `message` which is a substring search on the alert text itself.

If you want to join ignore clauses together, use a [json-logic](https://jsonlogic.com/) rule as value (in single quotes) to the `compound` keyword.  Example:

```
  discord:
    enable: false
    daily_stats: true
    wallet_events: true
    credentials:
      webhook_url: 'https://discord.com/api/webhooks/...'
    ignore:
      compound: '{"or": [ { "==": [ {"var": "priority"}, "low" ] }, { "==": [ {"var": "priority"}, "normal" ]} ]}'
``` 

The vars available are `priority`, `service`, `type`, and `message`. The `compound` statement syntax of json-logic can be a little tricky so [test it out](https://jsonlogic.com/play.html) first.  

* Example Rule: `{"or": [ { "==": [ {"var": "priority"}, "low" ] }, { "==": [ {"var": "priority"}, "normal" ]} ]}`
* Example Data: `{ "type" : "userx", "priority" : "low", "service" : "full_node", "message" : "Hello World" }`
* Example Result: true  -> Indicates that the alert *would* be ignored for a notifier as matches "priority==low".

# Troubleshooting

## Reset Blockchain Logs

If Chiadog is spamming multiple repeated alerts, it may be chewing on corrupted logs.  Here's how to remove the blockchain and chiadog logs
```
1) Stop Machinaris-Flax container.
2) Delete ~/.machinaris-flax/flax/mainnet/log/*
3) Delete ~/.machinaris-flax/chiadog/logs/*
4) Start Machinaris-Flax container up again.
```
Change to the particular container name like .machinaris, .machinaris-flora, etc

# Known Issues

## Chia Wallet Additions Not Alerting

Due to logging changes upstream by the Chia Network Inc (CNI) developers, Chiadog can no longer track wallet additions without switching to the very verbose DEBUG logging level.  [Suggestions to address this problem](https://github.com/Chia-Network/chia-blockchain/issues/11955) with Chia logging were rejected by CNI.

The workaround for this unforunate situation with the defunct Chiadog project, might be worked around by switching to the DEBUG log level.  This can be done on the Settings | Farming page of Machinaris, choose your fullnode worker and the 'Chia' blockchain.  Then search for:
`log_level: INFO` and change it to `log_level: DEBUG`, then hit the Save button.  NOTE, on save the Chia blockchain services will be restarted with this more verbose logging enabled.