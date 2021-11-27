# Push messages to Telegram
Push system messages of RMPS to a (personal) Telegram-bot aka push notifications. Type of messages which are sent is by user-configuration.

* https://www.geeksforgeeks.org/send-message-to-telegram-user-using-python/

## Messages
* scans api-log for errors/404
* boot, shutdown server
* update-command
* ssh-access
* files transcoded by transcoder-log: transcoded to mp3: <> 0 || transcoded to ogg: <> 0 
* backup start/end

## Projects
1. Create framework for sending messages (hard-code API-credentials)
1. Use /media/usbdata/rpms/config/telegram-settings.json for storing API-credentials
1. Implement all messages; each types included by user configuration
1. API: show settings in telegram-settings.json api/GetTelegramSettings
1. API: modify settings in telegram-settings.json api/SetTelegramSettingApiKey etc.
1. API: extend API-documentation /api/GetApiList
1. API: create test for each new call
1. Documentation in README.md
1. Adding feature in revision.json

